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
| A few settings, like a chosen colour | `UserDefaults`. Never for passwords or tokens: those go in the Keychain. |
| Thousands, searched and sorted | SwiftData. A real database without the ceremony, built for SwiftUI. |
| On my iPhone and iPad too | SwiftData with iCloud: CloudKit underneath, with two capabilities switched on, iCloud (CloudKit) and Background Modes › Remote notifications. That's the gotcha. See the [sync side trip](../side-trips/sync.md). |
| An older app already on Core Data | Keep Core Data. A rewrite is a project of its own, not a step on this road. |

How many is only a start. Also weigh how often it changes, whether things link to each other, and whether it must sync. Use the simplest storage that does the job, and write the choice and the reason in `DECISIONS.md`.

## Patterns

- "One place that owns the data": a store, a single source of truth. Every screen reads from it.
- "Keep every screen in step with the data": `@Observable` on the store.

## The gotchas

- A new saved property can stop old saved data loading: the decoding Swift writes for you still expects every key, default or not. Decode new properties with `decodeIfPresent` and a fallback, keep a version number in the file, and keep a saved file from the last version as a test. Renaming or removing a property needs the same care. For SwiftData, use its schema versions and a migration plan.
- Never replace data that won't load with a fresh empty file. Keep a copy, show an error the person can act on, and save atomically, one write at a time.
- Saving on every keystroke on the main thread stutters. Stop 5 fixes it if it bites.
- Dates: store them as dates, not strings, and decide whose time zone a "day" is.

## Done when

Data survives quitting and relaunching the app on a phone. The first unit test checks that something saved comes back the same, and, once there's been a release, that the last version's saved file still opens.

## Homework

Apple Developer Documentation: SwiftData (or, for a JSON file, Encoding and Decoding Custom Types). A reading, about 15 minutes.
