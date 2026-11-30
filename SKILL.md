---
name: reducer-architecture
description: Use for any request related to `ReducerArchitecture` or TRA, or whenever the codebase uses the `ReducerArchitecture` package.
---

# Reducer Architecture

Mirror the conventions in the SyncUpsTRA reference app unless the target codebase already has a narrower local pattern. Resolve any `SyncUps/...` example path in this skill against the `master` branch of [SyncUpsTRA on GitHub](https://github.com/ilyathewhite/SyncUpsTRA). Resolve any ReducerArchitecture repo-relative path in this skill, such as `Sources/ReducerArchitecture/...`, against the `master` branch of [ReducerArchitecture on GitHub](https://github.com/ilyathewhite/ReducerArchitecture). Prefer the package's existing store and effect APIs over importing TCA-style conventions or inventing new abstractions.

## Quick Start

- Read `references/feature-patterns.md` before adding or refactoring a feature. It is the detailed guide for feature structure, reducer boundaries, and environment wiring.
- Read `references/child-store-patterns.md` when the feature uses child stores, view-owned auxiliary stores, or parent/child composition.
- Read `references/overlay-patterns.md` when the feature uses sheets or alerts.
- Read `references/async-state-patterns.md` when the feature uses `AsyncTaskValue` or other async UI state patterns.
- Read `references/testing-patterns.md` before adding tests or reviewing coverage.
- Read `references/package-api.md` when you need the exact ReducerArchitecture surface area or template shape.

## Non-Negotiables

- Split features into `<Feature>.swift` for the store namespace and `<Feature>UI.swift` for SwiftUI. Add `<Feature>Env.swift` and `<Feature>State.swift` when they make the feature easier to scan.
- Treat each feature as one namespace providing `ContentView`, `StoreState`, `MutatingAction`, `EffectAction`, `StoreEnvironment`, `PublishedValue`, `reduce`, and `runEffect`.
- Keep `static func store(...)` limited to building the initial state and returning `Store(initialState, env: nil)`. In `.connectOnAppear`, install `store.environment` and establish cross-store bindings, then send any startup actions.
- Register children that live for the parent’s lifetime with `addChildIfNeeded` in the parent’s `ContentView.init` so they are available on the first render. Register conditional children with `addChild` when needed. If the initial state calls for a conditional child, register it in `.connectOnAppear`.
- Keep only view-system state in `ContentView`; put feature state, derived values, and coordination state in `StoreState`.
- UI event handlers must only trigger semantic store actions, directly or through the store's binding, publish, and cancel helpers. Keep feature decisions, calculations, state mutations, and side effects out of views.
- Route every user-initiated animation through animated store actions. Views declare transitions and render the resulting state; they must not initiate these animations with `withAnimation` or state-observing animation modifiers.
- Do not use `.onChange()` in views for logic or animations. Handle reactions through reducers, effects, or store bindings.
- Compose UI from small, focused `View` types. Extract sections into views instead of growing a large view with computed view properties or UI-building functions.
- Keep UI files small. Treat a growing `<Feature>UI.swift` as a signal to extract feature-owned views into `<Feature>Views/`, one view per file; moving a large body into helper properties or functions is not sufficient.
- `reduce` must be a pure state transition. Given the same `StoreState` and `MutatingAction`, it must produce the same updated state and return the same effect. It may mutate the supplied state and call pure helpers. Read and write external state in `runEffect` through `StoreEnvironment`, including synchronous access hidden behind a helper or computed property. Keep dependency calls, async work, overlays, timers, and persistence in `runEffect`.
- Use `MutatingAction` only for direct state changes. Use `EffectAction` for dependency work, async work, overlays, child-store coordination, and other non-mutating triggers.
- Keep workflow coordination visible in store actions and state transitions instead of burying it inside environment closures.
- Prefer `store.publish(...)`, `store.cancel()`, `store.binding(...)`, and the built-in async effect helpers over ad hoc callbacks or manually started tasks.
- Treat `bind` as a source-to-target bridge. Prefer child -> parent observation; use parent -> child binding only for simple mirrored input.

## Workflow

1. Build `ContentView` first so the UI reveals the actions the store must support.
2. Add the `StoreState` needed to drive that UI.
3. Implement `reduce` and `runEffect`.
4. For each changed reducer case, trace its reads and writes through the helpers it calls. With the same state and action, could a change to a shared store, a saved preference, or the current time change the result? Could running the reducer change anything outside the supplied state? If either answer is yes, move that access into an effect.
5. Add the minimal `StoreEnvironment` surface still required by those effects.
6. Connect bindings, child stores, and environment hookup in the UI.
7. Check the changed UI against these event, animation, observation, and view-composition rules; compare against the closest SyncUpsTRA example and add matching tests.

## Avoid

- Do not call app dependencies from `reduce`.
- Do not wire full environments at arbitrary call sites unless the target codebase already does that consistently.
- Do not make an action mutating when it actually represents effect work.
- Do not hide feature logic inside `StoreEnvironment` when it should stay visible as actions and state transitions.
- Do not move persistence or coordination into random view callbacks when an env helper or reducer effect should own it.
