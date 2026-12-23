# Stop 3: The data

Decide what's kept, where, and in what shape. Changing the shape of saved data later needs a migration.

## Ask

- Roughly how many things will it hold: a handful, hundreds, thousands?
- Do you need to search or sort them?
- Should it work offline, on a plane?
- On your iPad too? Shared with anyone?
- Is this an older app that already saves data some way?

## What falls out

| If they said | Then |
| --- | --- |
| A few hundred things, this phone only | A JSON file with `Codable`. Simple, readable, easy to back up. |
| Thousands, searched and sorted | SwiftData. A real database without the ceremony, built for SwiftUI. |
| On my iPhone and iPad too | SwiftData with iCloud: CloudKit underneath, plus the iCloud capability switched on. That's the gotcha. See the [sync side trip](../side-trips/sync.md). |
| An older app already on Core Data | Keep Core Data. A rewrite is a project of its own, not a step on this road. |

Write the choice and the reason in `DECISIONS.md`.

## Patterns

- "One place that owns the data": a store, a single source of truth. Every screen reads from it.
- "Keep every screen in step with the data": `@Observable` on the store.

## The gotchas

- Renaming or removing a saved property breaks old saved data. Add new properties with defaults; keep it append-only where you can.
- Saving on every keystroke on the main thread stutters. Stop 5 fixes it if it bites.
- Dates: store them as dates, not strings, and decide whose time zone a "day" is.

## Done when

Data survives quitting and relaunching the app on a phone. The first unit test checks that something saved comes back the same.

## Homework

Apple Developer Documentation: SwiftData (or, for a JSON file, Encoding and Decoding Custom Types). A reading, about 15 minutes.
