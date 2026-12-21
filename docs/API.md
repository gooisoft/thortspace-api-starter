# Thortspace API (`Thortspace.Headless`)

Thortspace exposes its engine — the same one the desktop app uses for editing, cloud sync and realtime
collaboration — as a referenceable .NET library, **`Thortspace.Headless.dll`**. You reference it, construct an
engine, and call its methods **in your own process**. No socket, server or network layer sits between your code
and the engine. This page is the reference; the [starter project](../README.md) is a worked example.

> There is also an **MCP** surface that re-exposes this same engine as self-describing tools, so an AI client can
> drive Thortspace with no code: the bundled **standalone stdio server** `Thortspace.Mcp.exe` (the no-code twin of
> this DLL path), plus an in-app HTTP server for the running desktop app. See *The standalone MCP server* in the
> README. Everything below is the direct API.

## Referencing it

Add the [**`Thortspace.Headless`** NuGet package](https://www.nuget.org/packages/Thortspace.Headless). It carries
the whole engine and its dependencies, so you do not need the Thortspace app installed:

```xml
<PackageReference Include="Thortspace.Headless" Version="1.6.959" />
```

Target **`net8.0-windows`** (the engine is Windows-targeted). The package number is the Thortspace release it was
built from, so take the newest. The engine ships **obfuscated**: its public API names are kept, its internals are
not exposed.

## Construction

```csharp
using Thortspace.Headless;

var engine = new HeadlessEngine(cacheDir);   // cacheDir holds this client's install id + local state
```

One engine owns a single background work pump; all calls are marshalled onto it for you. Use a **distinct
`cacheDir` per concurrent instance** (each is a separate identity / collaboration participant). There is no
`Dispose` — the pump is a background thread, so the process can simply exit.

## Requirements, versions & account tiers

**Versions.** Use the newest package; there is no upper bound. Members added after the first public releases are
marked with the version that brought them (for example **1.6.954**). Everything unmarked has been there since
**1.6.721**.

**Account tiers.** Almost the entire API works on a **free** account — creating a **public** sphere and *all*
content building: thorts, groups, typed paths, categories, arrangements, layout, and *authoring* journeys. Only
two things need a **sync-enabled** account (marked **⭐** below — that's Premium / Subscriber / Trial / a member
of a paid organisation):

- **⭐ Saving a _private_ sphere** — `SaveAsync` after `SetSpherePublic(false)`, or a sphere created private. On a
  free account a private sphere is frozen and `SaveAsync` returns `400`. (A **public** sphere saves on any tier.)
- **⭐ Persisting a journey** — `CreateTrip` / `AddTripStep` *author* fine on any account, but the trip only
  *saves* to the cloud on a sync-enabled account (same gate as a private sphere).

Everything not marked ⭐ is **free**. Status codes you'll see: `OK` success · `Unauthorized` bad login ·
`400` save rejected (frozen private sphere on a free account) · `403` sphere-count limit reached.

## The surface — `IAgentEngine`

`HeadlessEngine` implements `IAgentEngine`. Methods that hit the cloud are `async`; structural edits are
synchronous (marshalled + applied on the engine pump, laid out as they apply).

### Auth, session & lifecycle

| Member | Signature | Notes |
|---|---|---|
| `LoginAsync` | `Task<HttpStatusCode>` `(email, password)` | `OK` on success; sphere list syncs shortly after |
| `RegisterAsync` | `Task<HttpStatusCode>` `(email, password)` | |
| `ListSpheres` | `List<string>` `()` | cloud ids of synced spheres |
| `SearchSpheresAsync` | `Task<object>` `(query, scope, limit)` | search ALL spheres the account can access: `"mine"` (own + shared-with-me), `"public"` (the public library), `"all"`. Returns `{ count, results[] }`; rows carry `sphereId`, `cloudId`, title, owner and `ownedByMe`/`sharedWithMe`/`public`/`paywalled`/`canCopy`/`canEdit` flags |
| `CreateSphereAsync` | `Task<(HttpStatusCode code, string localId, long cloudId)>` `(name, isPublic)` | creates only — **does not open**; call `OpenSphereAsync(localId)` next |
| `OpenSphereAsync` | `Task<(HttpStatusCode code, string sphereId)>` `(sphereIdOrCloud)` | local id **or** numeric cloud id; becomes the editable session |
| `NewLocalSphere` | `void` `()` | in-memory sphere, no cloud (handy for testing) |
| `SaveAsync` | `Task<HttpStatusCode>` `()` | cloud session only; **⭐ for a _private_ sphere** (a public sphere saves on any tier); `400` = sphere frozen (see below) |
| `DeleteSphere` | `bool` `(cloudOrLocalId)` | ⛔ **permanently** deletes a sphere, for everyone it was shared with; it cannot be undone. `false` for an id this account does not know. Open another sphere first rather than deleting the one you have open |
| `HostSession` | `bool` `()` | host/join the realtime collaboration session for the open sphere |
| `IsLoggedIn` / `HasSession` / `SessionIsCloud` / `CurrentSphereId` | properties | state |
| `CurrentSphereReadOnly` | property | `true` while this account cannot edit the open sphere (someone else's sphere without edit permission, an archived sphere, or one still loading). Don't edit while it is `true`: the cloud refuses the save |
| `SphereChanged` | `event Action<object>` | coalesced change signal (incl. a collaborator's edits) — carries a fresh snapshot |

### Content (layout-aware)

| Member | Signature | Notes |
|---|---|---|
| `AddThort` | `Guid` `(text, groupId?, nearThortId?, nearGroupId?, link?, markAi=false, placement?)` | **placement:** `groupId` adds into that group (thorts form a hex lattice); `nearThortId`/`nearGroupId` places near the target; else `placement` `"spread"`/`"cluster"` or the radius default. `link` attaches an http(s) URL. A leading `#` highlights a word. |
| `SetThortText` | `bool` `(thortId, text)` | |
| `DeleteThort` | `bool` `(thortId)` | also removes paths to/from it |
| `Connect` | `object` `(from, to, relationship)` | `from`/`to` may be thort **or** group ids; `relationship` is a free label reused by name |
| `Disconnect` | `bool` `(from, to)` | removes the path either direction |
| `CreateGroup` | `Guid` `(IEnumerable<Guid> thortIds, placement?)` | moves the given thorts into a new group, near where they were |
| `MoveGroup` | `bool` `(groupId, x, y, z)` | (x,y,z) is a direction vector projected onto the sphere surface |
| `MoveThort` | `bool` `(thortId, targetGroupId?, x?, y?)` | move into a group and/or reposition within it |
| `RenameGroup` | `bool` `(groupId, name)` | |
| `GroupOfThort` | `Guid?` `(thortId)` | |
| `SetThortCategory` | `bool` `(thortId, categoryRef)` | apply a category (colour / cross-cutting dimension) to a thort. `categoryRef` = id, name or colour word |
| `SetGroupCategory` | `bool` `(groupId, categoryRef)` | apply a category to a whole **group** — colours its boundary circle + name plate. `"none"` (or `null`) returns it to the theme's group colour. Applies in **every arrangement** |
| `AddOutline` | `int` `(text)` | **1.6.954** add Markdown or plain text as thorts in ONE transaction: `## Heading` starts a named group, `- item` bullets are its thorts, bullets before any heading form an unnamed group, a top `# Title` is skipped, and `[text](url)` or a bare URL becomes the thort's link. Plain lines become thorts in one group. Returns how many were added |
| `SphereOutline` | `string` `()` | **1.6.954** the open sphere as a Markdown outline (the app's Copy Sphere as Text): unnamed groups first as bullets, then each named group as a heading with its thorts as bullets. `AddOutline` takes the same text back in |
| `SeparateThort` | `bool` `(thortId)` | take one thort out of its group into a group of its own, leaving the rest intact |
| `GroupByCategory` | `object` `(categorySetId?)` | replace the groups with ONE group per category, each thort moved into the group for its category. `null` = the applied category set |
| `SearchPicturesAsync` | `Task<object>` `(query, limit)` | **1.6.910** search a photograph library for a picture to put on a thort; returns `{title, url, thumbnailUrl}` candidates (no portraits of named people, no logos) |
| `SetThortPictureAsync` | `Task<object>` `(thortId, url, thumbnailUrl, name)` | **1.6.910** put a picture on a thort, using a url from `SearchPicturesAsync`. The image is copied into the account's own picture library first |
| `ClearThortPicture` | `bool` `(thortId)` | **1.6.910** take the picture off a thort, leaving its text |
| `AddCategory` | `Guid` `(name, r?, g?, b?)` | new category in the primary set (rgb 0–255) |
| `RenameCategory` / `RemoveCategory` | `bool` | |
| `RecolourCategory` | `bool` `(catId, r, g, b, textR?, textG?, textB?)` | background + optional text colour. Keep backgrounds **pastel** (prefer `RenameCategory`); if a background is strong/dark, set whitish text. |
| `AddCategorySet` / `RenameCategorySet` / `RemoveCategorySet` | `Guid` / `bool` | a category set is a separate colouring dimension (keeps ≥1) |
| `SetDefaultCategory` | `bool` `(catId)` | |
| `RenamePathType` / `RecolourPathType` / `ReorderPathTypes` | `bool` | relationship types; full colours belong on paths |
| `CreateArrangement` | `Guid` `(name)` | copy the current layout into a new, independently-rearrangeable view (non-destructive reframe) |
| `SwitchArrangement` / `RenameArrangement` / `DeleteArrangement` / `ReorderArrangements` | `bool` | which arrangement edits/snapshots target; manage the set (keeps ≥1) |
| `RenameSphere` / `SetSpherePublic` | `bool` | the open sphere's title / publish state. **⭐ a _private_ sphere needs a sync-enabled account to save** |
| `SetSphereRadius` | `bool` `(radius, out error)` | **1.6.910** how big the sphere is in this arrangement: 40–420, default 140. A few groups on a large sphere read as empty space |
| `SetTheme` | `bool` `(themeName, backdropR?, backdropG?, backdropB?, sphere1R?, sphere1G?, sphere1B?, sphere2R?, sphere2G?, sphere2B?, surfaceTexture, out error)` | **1.6.910** how the sphere looks: a built-in theme by name and/or your own backdrop colour, two-tone sphere-surface colours (0–255) and surface texture. `null` leaves a part as it is |
| `SetSphereTheme` | `bool` `(backdropR, backdropG, backdropB, sphere1R, sphere1G, sphere1B, sphere2R, sphere2G, sphere2B)` | the colours-only form of `SetTheme` |
| `ListThemes` | `object` `()` | **1.6.910** the theme names `SetTheme` accepts, the surface textures that ship with the app, and the theme in force |
| `LinkSphereAsync` | `Task<(HttpStatusCode code, string otherLocalId, long otherCloudId)>` `(otherSphereIdOrCloud, nearGroupId?)` | link the open sphere to ANOTHER (bidirectional neighbourhood link, same as the app's "Add Link to Sphere"); loads the other sphere if needed. Both spheres must be on your account. Returns the linked sphere's ids — pass `otherLocalId` to `AddTripStep`'s `networkSphereId` so one journey **spans both spheres**. |
| `EmbedSphereAsync` | `Task<(HttpStatusCode code, string portalThortId)>` `(otherSphereIdOrCloud, nearGroupId?)` | ONE-WAY embed of ANY accessible sphere — **including a public sphere by another author** — as a portal thort on the open sphere (the app's "drag a sphere onto your sphere"). Connect two portals with a pathstep to build a meta-analysis hub. |
| `BeginEditBatch` / `EndEditBatch` | `void` `()` | bracket a burst of edits so they commit as ONE transaction instead of one per call (call `EndEditBatch` in a `finally`). Idempotent / nestable; a no-op where batching doesn't apply. Use around multi-op turns for snappier application. |
| `Relayout` | `void` `()` | auto-movement: coagulates thorts within groups **and** spreads groups apart |
| `Coagulate` | `void` `()` | tidy each group into a hex lattice **without** spreading groups apart |
| `ArrangeGroup` | `bool` `(groupId, formation)` | re-lay a group's thorts: `"hex"` (default), `"line"`, `"ring"`, `"square"`, `"freeform"` |
| `Arrange` | `object` `(scope?, style?, spacing?, reduceCrossings)` | topology-aware layout: clusters related groups + **reduces path crossings** (chain→arc, star→spokes, tree→layered, cycle→ring). `scope` null = whole arrangement; `spacing` `"spread"`/`"cluster"`. |
| `OptimiseGroupLayout` | `object` `(iterations, capDegrees)` | **1.6.910** lay the groups out so the paths **between** groups are as short as possible, with no group crowding another and few crossings; `0, 0` = the defaults. ⚠️ Not for an arrangement whose positions carry meaning (a spectrum, a timeline, a ranking) |
| `Untangle` | `object` `(scope?, turnGroups, maxGroupMoveDegrees)` | **1.6.921** remove unnecessary path crossings with the smallest changes: swap thorts between their group's slots, turn a group about its own axis (`turnGroups`), and nudge a group a few degrees (MCP default 10). Keeps the layout you have, so it is safe where positions carry meaning. Returns crossings before/after and the ones it could not remove |
| `DistributeGroups` | `object` `()` | spread ALL groups as evenly as possible over the whole sphere (the app's Distribute Groups). Ignores paths |
| `GatherGroups` | `object` `(scope?, side?, spreadDegrees?)` | the inverse: bring groups close together on one side, keeping their relative layout. `side` = a group id or name, or `front`/`back`/`left`/`right`/`up`/`down`, or `null` for their own centre; `spreadDegrees` default 40 |
| `EncircleGroup` | `object` `(coreGroupId)` | arrange the groups path-connected to one core group in a ring around it; unconnected groups stay put |
| `ArrangeLinks` | `int` `()` | spread the open sphere's links to OTHER spheres evenly around the arrangement, so its neighbours don't pile up. Call once per arrangement, after the sphere's own layout |
| `Snapshot` | `object` `()` | current state of the open sphere (shape below) |

### Journeys (guided "trips") &nbsp; ⭐ *authoring is free; persisting needs a sync-enabled account*

A journey is an ordered sequence of view-steps; each step records an arrangement, a focus node and a narration.
The camera is **derived from the focus at playback**, so authoring just sets focus + framing. Authoring works
headless; **persisting a journey to the cloud needs a sync-enabled account** (same gate as a private sphere).
Playback is in-app (Present mode) only. A journey can **span linked spheres**: `LinkSphereAsync` two spheres,
then give a step a `networkSphereId` so it shows the linked sphere as a neighbour — the tour travels between them.

| Member | Signature | Notes |
|---|---|---|
| `CreateTrip` | `string` `(name)` | returns the trip id |
| `AddTripStep` | `bool` `(tripId, description, arrangementId?, focusGroupId?, focusThortId?, name?, framing?, networkSphereId?, networkArrangementId?)` | `framing`: `"group"` (default), `"thort"`, `"wide"`/`"overview"`, `"neighbourhood"`. A focus-less overview step aims at the content centroid. Set `networkSphereId` (a sphere linked via `LinkSphereAsync`) to make a **cross-sphere step** that shows the linked sphere as a neighbour — neighbourhood framing is applied automatically. |
| `ListTrips` / `GetTrip` | `object` | list / fetch one trip's steps — each step reports its narration, arrangement, focus (`raisedThort` for thort-framed steps) and framing |
| `RenameTrip` / `SetTripPublic` | `bool` | |
| `EditTripStep` / `DeleteTripStep` / `ReorderTripSteps` | `bool` | edit by 0-based step index |
| `DeleteTrip` | `bool` `(tripId)` | |
| `PlayTrip` | `bool` `(tripId)` | **in-app only** — start Present-mode playback in the running app; inert on `HeadlessEngine` |

`Snapshot()` also carries a `journeys` section — the account's journeys with steps on the open sphere
(id, name, isPublic, ordered step names + truncated descriptions) — so a program (or AI) can see at a
glance what tours already exist before authoring another.

### `Snapshot()` shape

```json
{
  "arrangementId": "<guid>",
  "radius": 140,
  "collaborating": true,
  "arrangements": [ { "id": "<guid>", "name": "Initial" } ],
  "thorts":  [ { "id": "<guid>", "text": "...", "groupId": "<guid|null>", "categoryId": "<guid|null>" } ],
  "groups":  [ { "id": "<guid>", "name": "...", "location": { "x": .., "y": .., "z": .. }, "categoryId": "<guid|null>", "thortIds": ["<guid>", ...] } ],
  "paths":   [ { "from": "<guid>", "to": "<guid>", "relationship": "responds-to" } ],
  "pathTypes":   [ { "id": "<guid>", "name": "...", "color": {"r":..,"g":..,"b":..} } ],
  "categorySet": { "id": "<guid>", "name": "...", "categories": [ { "id": "<guid>", "name": "...", "color": {"r":..,"g":..,"b":..} } ] },
  "categorySets": [ { "id": "<guid>", "name": "Colours" } ],
  "journeys": [ { "id": "...", "name": "...", "isPublic": false, "steps": [ { "name": "...", "description": "..." } ] } ]
}
```

`location` is the group's position on the sphere (radius ~140). Use group `location` + thort `groupId` to reason
about *what is near what* when placing new content.

### In-app-only members

`IAgentEngine` also carries members that only do something when the engine is the **running desktop app's**
adapter (the in-app MCP host) — they drive the live camera/UI or the app's built-in AI collaborator. On
`HeadlessEngine` they are inert (they return `false` / report unsupported), so a headless program can ignore
them:

| Member | What it does (in the running app) |
|---|---|
| `NavigateTo(nodeId)` / `SetWorkingMode(mode)` | camera focus on a node / switch think·do·explore·present·archive |
| `PlayTrip(tripId)` | Present-mode journey playback |
| `ShowGuidanceCallout` / `ShowCustomCallout` / `ClearGuidanceCallout` | push/clear a self-teaching callout pointing at a thort or group |
| `SendChatMessage(text)` / `TellAi(text)` | AI → user chat delivery / user → built-in-AI message injection |
| `PresentGate` / `GuidanceState` / `SetAiPosture` / `AiPosture` / `SetAiThinking` | the onboarding-AI's learning-gate and posture controls |
| `IsUserInteracting` / `IsGuidanceGateActive` | live-app interaction state (always `false` headless) |
| `TeachOnly` / `NoticeOnly` / `SocraticEnabled` / `AnswersOnlyWhenAsked` / `UserContext()` | which of the built-in AI's switches the user has on, and what it knows about the person (device, experience) |
| `FrameStats()` | the app's frame-rate counters as `key=value;...` text; read twice and subtract for a clean window |

## Notes that bite

- **Create then open.** `CreateSphereAsync` does not bind the session — follow it with `OpenSphereAsync(localId)`
  before editing. Subsequent edits target the open sphere.
- **Public vs private saves.** A **public** sphere saves on any account tier. A **private** sphere needs a
  sync-enabled account (Premium / Subscriber / Trial / paid-org member); otherwise the new sphere is frozen and
  `SaveAsync` returns `400`.
- **Collaboration connect is slow & variable** (it races candidate addresses + TLS). After `HostSession`, poll
  `Snapshot().collaborating` (or watch `SphereChanged`) rather than editing on a fixed timer.
- **Journeys need a sync-enabled account.** `CreateTrip`/`AddTripStep` work on any account, but the trip only
  *persists* to the cloud on a sync-enabled account (same gate as a private sphere).
- **Keep category backgrounds pastel.** The default palette is pastel by design so paths + dark text read over
  it — *rename* categories rather than recolouring them strong; reserve full colours for path types.
- **A group's category is independent of its thorts'.** `SetGroupCategory` colours the group; it does *not*
  colour the thorts inside it, and `SetThortCategory` does not change the group. That is deliberate — it lets you
  carry two dimensions at once (group colour = what this cluster is, thort colour = a dimension cutting across
  every cluster), read at two distances.
- **A group's category spans every arrangement.** "New arrangement" forks the groups keeping their GUIDs, so a
  group is the *same group* seen in each layout and its colour follows its identity. There is no per-arrangement
  group colour, and asking for one would make a sphere's edit history disagree with itself.
- **A group has only two colour states**: a category, or the theme's group colour. Unlike a thort it does *not*
  fall back to the category set's default category, so `"none"` is a real destination, not a no-op.

## Concepts in one paragraph

A **sphere** holds **thorts** (notes) arranged into **groups** on the surface of a sphere; **paths** are typed
relationships between thorts and/or groups; **categories** colour thorts *and groups* along a cross-cutting dimension; an
**arrangement** is a saved spatial layout, so the same content can be re-framed several ways non-destructively.
Spatial placement *is* meaning in Thortspace — put related things near each other and use relationships and
arrangements to express structure, rather than dumping a flat list.
