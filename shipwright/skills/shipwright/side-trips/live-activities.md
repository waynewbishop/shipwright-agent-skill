# Side trip: Lock Screen and Live Activities

For something going on right now: a delivery, a workout, a game score, a timer.

## Ask

- What changes while it's happening, and how often?
- When does it end? What should it say then?

## What it takes

- ActivityKit for the Live Activity, drawn with WidgetKit in the widget extension.
- `NSSupportsLiveActivities` set to YES in the app's Info.plist. No special entitlement for local updates.
- Push updates from a server need push notifications set up; start with updates from the app.

## The gotchas

- A Live Activity lasts up to about eight hours, and then iOS ends it. Plan the end state.
- Updates are budgeted. Show what changed, not a stopwatch you push every second: use the system's live timer text for counting.
- The Lock Screen is public. Show nothing private.

## Homework

Human Interface Guidelines: Live Activities. A reading, about 15 minutes.
