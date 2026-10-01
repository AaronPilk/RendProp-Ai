# Crash in 1.0.3 (37) — `toolboxSection` stack overflow in Swift type metadata

**Reporter:** Richard Tocado (rtocado@rtocado.com), internal tester
**Build:** 1.0.3 (37) · iPhone18,2 (17 Pro Max) · iOS 26.6.2 · arm64e
**When:** 2026-10-01 17:44:48 EDT — **8 seconds after launch**
**Owner:** whoever holds `fix/listing-first-tour-20261001` (this is that branch's code,
not `claude/call-fixes-20260917`)

## It is not a logic bug

```
Exception Type:    EXC_BAD_ACCESS (SIGSEGV)
Exception Subtype: KERN_PROTECTION_FAILURE at 0x000000016af575f0
Exception Message: Could not determine thread index for stack guard region
```

`KERN_PROTECTION_FAILURE` on a **stack guard page** = the main thread ran off the
end of its stack. Thread 0, frames 0–60, are nothing but two functions calling
each other:

```
decodeMangledType -> decodeGenericArgs -> decodeMangledType -> ...
```

The only app frames in the whole trace:

```
61  Rendprop  __swift_instantiateConcreteTypeFromMangledNameV2 + 64
62  Rendprop  closure #1 in closure #3 in FlythroughDetailView.toolboxSection.getter + 196
63  SwiftUI   LazyVGrid.init(columns:alignment:spacing:pinnedViews:content:) + 316
```

## Cause

`FlythroughDetailView.toolboxSection` builds a `LazyVGrid` containing, in ONE
`@ViewBuilder`:

- **7** direct children (`NavigationLink` / `Button`)
- **3** `if`/`else` branches
- **18** modifiers on those children (`.buttonStyle`, `.disabled`, `.accessibilityIdentifier`)

Every sibling nests another `TupleView<…>`; every modifier wraps another
`ModifiedContent<…>`; every conditional adds a `_ConditionalContent<…>`. Nobody
ever writes that type down — it exists only as a mangled name that the runtime
must decode **recursively, one stack frame per nesting level**, the first time
the type is instantiated. The enclosing `body` then chains **20 more** modifiers
on top of it.

The depth was already marginal. It went over.

### Why it hit one tester and not the others
Those three `if`/`else` branches mean **different data instantiates a different,
deeper type**: listing vs. no listing, sample vs. real, aerial present vs. not.
Richard's state reached the deep branch. Aaron and Stephenie have not — *yet*.

**Do not treat "works on my phone" as fixed.** It will keep catching people
semi-randomly, and it is a launch-path crash, so the ones it catches lose the app
entirely.

## Fix: give the types names

Shrinking the UI is not the fix and neither is reordering tiles. The fix is to
stop the generic tree from nesting, by making each grid child **one named type**.

`toolCard` already takes only concrete types, so this extracts cleanly:

```swift
private func toolCard(_ title: String, _ sub: String, _ icon: String,
                      _ gradient: LinearGradient, ai: Bool = false,
                      dimmed: Bool = false) -> some View
```

### 1. Make the card a type (move the existing `toolCard` body in verbatim)

```swift
/// The toolbox tile's visuals, as its OWN type rather than an opaque return.
/// Named types are what keep the grid's mangled type name decodable — see the
/// 1.0.3 (37) crash. Do not fold this back into a method on the view.
private struct ToolCard: View {
    let title: String
    let sub: String
    let icon: String
    let gradient: LinearGradient
    var ai: Bool = false
    var dimmed: Bool = false

    var body: some View {
        // ...existing toolCard body, unchanged...
    }
}
```

### 2. Make the tile-plus-modifiers a type, so the grid's children are flat

```swift
private struct ToolButtonTile: View {
    let card: ToolCard          // concrete, not generic
    let identifier: String
    let disabled: Bool
    let action: () -> Void

    var body: some View {
        Button(action: action) { card }
            .buttonStyle(ScalePressStyle())
            .disabled(disabled)
            .accessibilityIdentifier(identifier)
    }
}

private struct ToolLinkTile: View {
    let card: ToolCard
    let identifier: String
    let disabled: Bool
    let destination: () -> AnyView   // ONE bounded erasure beats N generic levels

    var body: some View {
        NavigationLink { destination() } label: { card }
            .buttonStyle(ScalePressStyle())
            .disabled(disabled)
            .accessibilityIdentifier(identifier)
    }
}
```

The grid's content type then collapses from a deeply nested tower to roughly
`TupleView<(ToolLinkTile, ToolLinkTile, ToolButtonTile, …)>` — shallow, and the
mangled name decodes in a handful of frames.

### Stopgap if a build has to go out today
Wrap each grid child in `AnyView`. Type erasure flattens the tree immediately,
costs a little diffing performance, and is a much smaller diff. It is a patch,
not the fix — the named types are what should land.

## Verify like this, because a unit test will not catch it

A type-metadata crash reproduces only when the **real** concrete type is
instantiated for the first time on a device.

1. Build 38 to a **physical** iPhone (not the simulator — different stack limits).
2. Open a listing that **has** an asset, photos AND an aerial — the deep branch.
3. Then a **sample** listing, and a listing with **no** asset — the other branches.
4. Delete and reinstall first, so no cached metadata hides it.
5. Confirm with Richard on his own device and data before closing this out.

## Conflict warning

`FlythroughDetailView.swift` is being edited on two branches at once.
`claude/call-fixes-20260917` commit `0071443` changes `performEdit` in the same
file (AI edits supersede their source photo). Different function, same file —
expect a merge, and do not let one branch's copy clobber the other's.

## Evidence

Full crash log + `feedback.json` came from App Store Connect → TestFlight →
Crashes, feedback id `AAhk9n8DcdygFVLkvE1J2gE`.

**Not compiled.** The code above is a design, written without a Swift toolchain —
types read out of the tree, never built. Compile before trusting it.
