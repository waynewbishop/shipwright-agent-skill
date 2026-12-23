# Stop 2: The screens

Plan who shows what, and how you get back, before building. A sheet on top of a sheet gets lost.

## Ask

- What's the very first thing you see when it opens?
- From there, where do you tap, and what appears?
- How do you get back?
- Are there a few equal sections, like Today, History, Settings?
- Is anything a quick task you finish and dismiss, like adding an item?

## What falls out

| If they said | Then |
| --- | --- |
| Drill down into details | A navigation stack (`NavigationStack`): a list, tap, a detail, Back. |
| Two to five equal sections | A tab bar (`TabView`). |
| A quick task, then done | A sheet (`.sheet`), with Cancel and Done. |
| A yes-or-no before something drastic | A confirmation dialog. |

## Patterns, named when they matter

- "A screen, or a piece of one" is a View. Small views, each doing one thing.
- Keep what's shown separate from what's saved: views show data, they don't own it. That pays off at stop 3.

## The gotchas

- A sheet presenting another sheet. Decide which screen owns each one.
- Hard-coded sizes break on small phones and with large text. Use stacks and let text wrap.
- Sample data in previews, so every screen can be seen without running the app.

## See it first

Before building, show a design of every screen and how you move between them ([designs.md](../reference/designs.md)). Build once they say go ahead, and log it in `ROAD.md` under Designs.

## Done when

Every screen exists with sample data, you can tap through them all on a phone, and every path has a way back.

## Homework

Apple's SwiftUI tutorials: Introducing SwiftUI. Exercises, about 15 minutes.
