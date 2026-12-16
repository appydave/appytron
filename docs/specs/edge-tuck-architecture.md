# Edge tuck: architecture note (default capability for David's desktop apps)

**Purpose**: How "edge tuck" (an app collapses to a thin strip on a screen edge and comes back on one key) becomes a default capability across David's desktop apps, Electron and native, without the apps landing on top of each other.

**For Agents**: Architecture by appy-developer@exec (16 Dec 2026, Bruce relay of David ~11:10 Thai: "backlog and architecture, not implementation now"). Builds go to fli-developer@exec later, slice by slice, each on David's go. Backlog: [../backlog.md](../backlog.md) (16 Dec entry). Reference code: FliChat `~/dev/ad/flivideo/flichat/src/shared/tuck.ts` and `src/main/index.ts`.

## 1. What exists

- **FliChat (reference, Electron):** 30 px strip, 240 px tall, left or right edge, drag with a 20 px magnet, remembers edge, height and display across restart, falls back to the primary display when a saved one is gone. Keys: Shift+Cmd+Enter as a menu key (front app only; Herdr uses it globally for maximise), Shift+Cmd+\ as a global key. Pure maths in `tuck.ts`; main process moves the window.
- **Pocket Rocket (native Swift, not Electron):** wants the same, with three states: strip, sidebar, sidebar with camera preview (its backlog item 11).
- **The problem David saw (16 Dec screenshot):** FliChat's strip and Pocket Rocket on the same edge, on top of each other. Nothing today knows which apps hold which edge.

## 2. The decisions (my take; David can overrule any)

1. **One contract, two implementations, shared test vectors.** The capability is a short spec (this note, section 3) plus a JSON file of test cases (screens, claims, expected strip rectangles). The TypeScript version lives in `@appydave/core` (FliChat's `tuck.ts`, generalised); a small Swift port lives with Pocket Rocket. Both must pass the same vectors. No shared binary, no service to start.
2. **States are a list, cycled by Shift+Cmd+Enter.** State 0 is always the strip; the last is "open". FliChat: `[strip, open]`. Pocket Rocket: `[strip, sidebar, sidebar+camera]`. The key is a **menu key only** (front app), never global, so it never fights Herdr or another app.
3. **Global keys are opt-in and one per key.** Only one app may hold a given global shortcut. FliChat keeps Shift+Cmd+\; a new app that wants a global key names it in its dock claim and refuses to start the shortcut if another live claim holds it.
4. **The shared dock is a folder of claim files, not a service.** Each tucked app writes one file, `~/Library/Application Support/AppyDave/dock/<app-key>.json`, holding `{ app, pid, displayId, edge, offset, length, updatedAt }`. One file per app means no write races. Before tucking, an app reads every claim, ignores any whose `pid` is dead, and takes the first free slot on its edge. Un-tucking deletes its file. Any language can do this in a few lines.
5. **Slots stack along the edge.** On a left or right edge, strips stack top to bottom with an 8 px gap; on top or bottom, left to right. A dragged strip snaps to the nearest free slot. Order is first come; a fixed order (for example from `apps.json`) can come later if David wants it.
6. **Four edges, any screen.** Left and right strips are 30 x 240; top and bottom strips are 240 x 30. Displays by id with the existing fallback (`resolvePlace`), so the vertical third screen works the same way.
7. **No re-flow in version 1.** When an app un-tucks, the others stay where they are; the gap is reused by the next app to tuck. Live re-flow (apps watching the dock folder) is a later slice, and an Appy Services dock service only if file claims prove not enough.

```
 right edge of screen 2           claim files (~/Library/Application Support/AppyDave/dock/)
 ┌──┐  slot 0: flichat            flichat.json        {edge:"right", displayId:2, offset:0,   length:240}
 │  │                             pocket-rocket.json  {edge:"right", displayId:2, offset:248, length:240}
 └──┘
 ┌──┐  slot 1: pocket-rocket      a third app reads both, takes offset 496
 │  │
 └──┘
```

## 3. The contract (what every app implements)

| Piece | Rule |
|---|---|
| States | Ordered list; 0 = strip; Shift+Cmd+Enter (menu key) moves to the next, wrapping |
| Strip | 30 px thick, 240 px long, flush to the work area of its display |
| Place memory | edge, offset, displayId, saved on change, restored at start (fallback: primary display, same edge) |
| Dock claim | written on tuck, deleted on open and on quit; stale (dead pid) claims ignored |
| Slot choice | first free slot on the edge, 8 px gap; drag snaps to nearest free slot; magnet 20 px |
| Global key | optional; named in the claim; not registered if a live claim holds it |
| Click vs drag | under 4 px of movement = click (next state); more = drag |

## 4. Backlog (slices, smallest first; each needs David's go to build)

| # | Slice | Who | Notes |
|---|---|---|---|
| T1 | Find why FliChat won't pin on the left (David, 16 Dec) | fli-developer | `tuck.ts` has a left side, so likely the drag/snap or the saved place |
| T2 | Generalise `tuck.ts`: 4 edges, a states list, slot maths; move it to `@appydave/core`; write the JSON test vectors | fli-developer | FliChat keeps working as `[strip, open]` |
| T3 | Dock claim files + slot choice; FliChat adopts | fli-developer | the fix for the overlap David saw |
| T4 | Pocket Rocket Swift port against the same vectors, three states | fli-developer | its backlog item 11 |
| T5 | Mark it: `capabilities: ["edge-tuck"]` on apps in `apps.json`; a section in the appytron-conventions skill; create-appytron template includes it | appy-developer (registry), skills-orch (skill) | after T3 proves it |
| T6 | Later: re-flow on un-tuck; an order per edge; a dock service only if files fall short | later | not now |

## 5. Open for David

1. Do you want top and bottom edges now, or left and right first (my pick: left and right first; top and bottom in T2's maths but not in the UI until asked)?
2. Order on a shared edge: first come (my pick), or a fixed order per app?
3. Global keys: one app only today (FliChat's Shift+Cmd+\). Should there be one fleet key that tucks every app at once instead?
