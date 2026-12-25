# Gotchas

The "ah, that's why" list. Mention each one before it bites, at the stop where it belongs.

| Symptom | Why | Fix | Stop |
| --- | --- | --- | --- |
| Crashes the moment it asks for a permission | No usage description in Info.plist | Add the sentence for that permission | 4 |
| Works in the app, empty in the widget | The widget can't read the app's files | Same App Group on both targets; save into its container | 6 |
| "Cannot find in scope" in one target | The file isn't a member of that target | Check target membership | 4 |
| The widget won't build after adding a package | The package was added to the app target only | Add it to the widget target's frameworks | 4 |
| Screen freezes while loading | Heavy work on the main thread, even inside an `async` function | Run the work off the main actor and measure; `async` alone doesn't move it | 5 |
| "Main actor-isolated" warnings everywhere | Swift 6 checks threads strictly | Update the screen only on the main actor | 5 |
| Background work "never runs" | iOS decides when, and how long | Design for it not running; refresh when the app opens | 5 |
| Old saved data won't load after an update | A saved property was added, renamed or removed | Decode new properties with `decodeIfPresent` and a fallback; keep a saved file from the last version as a test | 3 |
| Works in Debug, broken in Release | Code inside `#if DEBUG`, or different settings | Test the Release build on a phone | 4 |
| Works in the Simulator, not on a phone (or the reverse) | No real motion, background or performance in the Simulator | Test on a real phone, early | 7 |
| A test fails "1200.0 ≠ 1200" | Decimal rounding | Compare within a tolerance | 7 |
| Few people allow notifications | Asked at launch, before they knew why | Ask at the moment it helps | 6 |
| Archive fails on signing | A capability on one target, not another; or the wrong team | Match capabilities across targets | 8 |
| Rejected for privacy | Labels don't match what the code reads | Answer the labels from the code | 8 |
| Bundle ID regret | It can't change once shipped | Choose it like a domain name at stop 4 | 4 |
