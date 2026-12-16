# AppyTron backlog

**Purpose**: capabilities every AppyTron (Electron) desktop app should get by default, waiting for design and an owner.

## 16 Dec 2026 · Edge tuck as a default capability, with a shared dock (David, to fli-developer, ~11:10 Thai). Backlog + architecture first, no build yet

- **David:** "this is a general capability that I'm going to want in the future with my apps. I think this is wonderful and works really well for FliChat … it could work really well for all my desktop applications too. That sort of stuff might need to be noted down in AppyTron as a capability that we want by default. It can be the reference implementation that our existing AppyTron applications could then inherit." And: "this is more about backlog and architecture than implementation right now."
- **Reference implementation:** FliChat edge tuck (`~/dev/ad/flivideo/flichat/src/shared/tuck.ts`, `src/main/index.ts` setTucked / snapPlace / registerHotkey): the window becomes a 30 px strip on a screen edge; drag with a magnet; left or right edge; remembers edge, height and display across restart. Keys (16 Dec): Shift+Cmd+Enter while the app is in front (same key as Herdr's maximise, so it is a menu key, never a global one), Shift+Cmd+\ from any app.
- **What the capability should be:**
  1. **States, cycled by Shift+Cmd+Enter:** at least strip ↔ open; apps may add more. First second user: Pocket Rocket (Swift, not Electron) wants three: strip → sidebar → sidebar with the camera preview.
  2. **Edges:** left, right, top, bottom, on any of the Mac's screens (David has three, one vertical).
  3. **A shared dock so apps don't collide:** several tucked apps on the same edge must stack, not overlap (David's screenshot 16 Dec: FliChat's strip and Pocket Rocket sitting on top of each other). Needs one place that hands out slots per edge per screen (a small file or local service every app reads), or a convention for heights.
  4. **Left pin:** David couldn't pin FliChat on the left on 16 Dec although tuck.ts has a left side: find out why first.
- **Open for David / an owner:** who owns cross-app desktop capabilities (no architect seat today; Bruce informed); whether the dock is an AppyTron package or a tiny shared service non-Electron apps (Pocket Rocket) can use too; the key per app when several are in front.
- **Architecture (appy-developer@exec, 16 Dec):** [specs/edge-tuck-architecture.md](specs/edge-tuck-architecture.md): one contract with shared test vectors (TypeScript in `@appydave/core`, a Swift port for Pocket Rocket), states cycled by a menu-only Shift+Cmd+Enter, a dock of per-app claim files (no service) so strips stack instead of overlapping, slices T1-T6. Owner of the architecture: appy-developer@exec; builds: fli-developer@exec.
- **Status:** architecture written; three questions for David in the note (section 5). Next = T1 (left-pin bug) and T2-T3 on his go.
