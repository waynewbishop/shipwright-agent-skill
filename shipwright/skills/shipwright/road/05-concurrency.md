# Stop 5: Doing work without freezing

One worker draws the screen. Give it heavy lifting and the app freezes. And iOS decides when background work runs, not you.

## Ask

- Does anything take a while: loading, saving, counting, downloading?
- Does anything happen every so often, like a clock ticking?
- Should anything keep going when the app is closed?

## What falls out

| If they said | Then |
| --- | --- |
| Waiting on the network or a file | `async` and `await`: the screen keeps drawing while it waits. Show the screen at once with what's ready. |
| Heavy counting or crunching | `async` alone doesn't move it: an async function can still run on the main thread. Check the project's Swift version and default isolation first, then run the work off the main actor (`@concurrent` where the toolchain has it) and hand a plain `Sendable` result back to the store. Measure on a phone before and after. |
| Something every second | A `Timer`, or `TimelineView` for a clock on screen. Stop it when the screen goes away. |
| Two things touch the same data | An `actor`: only one may touch it at a time. Between two `await`s things can still change, so check again after each one. |
| Keep going when closed | Background tasks: iOS runs them when it chooses, briefly. Design for "it may not run". |

## Plain words, then names

- "The one worker who draws the screen" → the main thread (`@MainActor`).
- "Wait without freezing" → `async` and `await`. Waiting isn't the same as working elsewhere: heavy work needs to be sent off the main thread on purpose.
- "Only one thing may touch this at a time" → an actor.
- "Who gets told when something happens" → delegation, or a callback.

## The gotchas

- Updating the screen from a background thread: Swift 6 now refuses to build it. The warning is the lesson.
- Background refresh isn't a schedule. Never promise "every 15 minutes".
- A timer that keeps running after its screen closes drains the battery.
- A slow answer can arrive after the person has moved on. Cancel the task when its screen goes, and ignore results that are out of date.
- Never switch off strict concurrency checking or reach for `@unchecked Sendable` just to quiet the warnings. Fix the cause.

## Done when

Nothing freezes, even with lots of data; the slow case has a test or a measured run on a real phone, compiled in the project's own Swift language mode. Don't assume a change fixed the slowness until it's measured.

## Homework

The Swift Programming Language: Concurrency. A reading, about 15 minutes.
