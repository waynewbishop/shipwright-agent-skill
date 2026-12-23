# Stop 5: Doing work without freezing

One worker draws the screen. Give it heavy lifting and the app freezes. And iOS decides when background work runs, not you.

## Ask

- Does anything take a while: loading, saving, counting, downloading?
- Does anything happen every so often, like a clock ticking?
- Should anything keep going when the app is closed?

## What falls out

| If they said | Then |
| --- | --- |
| Loading takes a while | Do it off the main thread with `async` and `await`, then show the result. Show the screen at once with what's ready. |
| Something every second | A `Timer`, or `TimelineView` for a clock on screen. Stop it when the screen goes away. |
| Two things touch the same data | An `actor`: only one may touch it at a time. |
| Keep going when closed | Background tasks: iOS runs them when it chooses, briefly. Design for "it may not run". |

## Plain words, then names

- "The one worker who draws the screen" → the main thread (`@MainActor`).
- "Wait without freezing" → `async` and `await`.
- "Only one thing may touch this at a time" → an actor.
- "Who gets told when something happens" → delegation, or a callback.

## The gotchas

- Updating the screen from a background thread: Swift 6 now refuses to build it. The warning is the lesson.
- Background refresh isn't a schedule. Never promise "every 15 minutes".
- A timer that keeps running after its screen closes drains the battery.

## Done when

Nothing freezes, even with lots of data; the slow case has a test or a measured run on a real phone.

## Homework

The Swift Programming Language: Concurrency. A reading, about 15 minutes.
