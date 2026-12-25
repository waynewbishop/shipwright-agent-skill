# Side trip: Lock Screen and Live Activities

For something going on right now: a delivery, a workout, a game score, a timer.

## Ask

- What changes while it's happening, and how often?
- When does it end? What should it say then?

## What it takes

- ActivityKit for the Live Activity, drawn with WidgetKit in the widget extension.
- `NSSupportsLiveActivities` set to YES in the app's Info.plist. No special entitlement for local updates.
- Push updates from a server need push notifications set up; start with updates from the app.

## The look

The Lock Screen is glass now: the clock, notifications and widgets all sit on it. A Live Activity painted in a solid brand colour sticks out. Let the card be glass like its neighbours, keep the app's accent colour for the one number that matters, and check it over a bright wallpaper and a dark one: a darker tint under the glass keeps that number readable. The Dynamic Island stays black; that's the system's.

## The gotchas

- A Live Activity lasts up to about eight hours, and then iOS ends it. Plan the end state.
- Updates are budgeted. Show what changed, not a stopwatch you push every second: use the system's live timer text for counting.
- The Lock Screen is public. Show nothing private.

## Homework

Human Interface Guidelines: Live Activities. A reading, about 15 minutes.
