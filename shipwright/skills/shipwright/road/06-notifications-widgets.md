# Stop 6: Notifications and widgets

Ways the app reaches people without being opened. A widget isn't the app: it can't read the app's files without a shared App Group, and it refreshes on a budget.

## Ask

- Should it remind you of anything? When, and how often is too often?
- Would something on your Home Screen save you opening the app? What, at a glance?

## What falls out

| If they said | Then |
| --- | --- |
| A reminder at a time | A local notification (UserNotifications). Ask permission at the moment it makes sense, not at launch. |
| Something at a glance | A widget (WidgetKit) with a timeline of entries. Small, medium, large. |
| Tap to do one thing | An App Intent: a button in a widget, or a Shortcut. |
| Something happening right now | The [Live Activities side trip](../side-trips/live-activities.md). |

## See it first

Show the widget at each size, and the notification's words, as a design before building ([designs.md](../reference/designs.md)).

## The checklist for a widget target

1. File › New › Target › Widget Extension.
2. The same App Group on the app and the widget target, spelled the same.
3. Save shared data into the App Group's container, not the app's own folder.
4. Add packages and shared files to the widget target too.
5. Tell the widget to reload when the data changes (`WidgetCenter.shared.reloadAllTimelines()`).

## The gotchas

- Asking for notification permission on first launch, before people know why: most say no, and you rarely get a second chance.
- A widget showing yesterday: it refreshes on a budget. Give it a timeline of future entries.
- Widgets can't run timers or scroll. Design for one glance.

## Done when

The notification arrives on a phone at the right time, and the widget shows real data from the app. If the app needs neither, mark this stop not needed in `ROAD.md` and move on.

## Homework

Human Interface Guidelines: Widgets. A reading, about 15 minutes.
