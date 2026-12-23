# Side trip: Health, motion and location

What each knows, how noisy it is, and what it costs in privacy.

## Ask

- What exactly do you need: steps, workouts, heart rate, how you move, where you are?
- Do you need where, or only that something happened?
- Is it while the app is open, or all day?

## What falls out

| If they need | Then | The gotcha |
| --- | --- | --- |
| Steps, workouts, heart rate | HealthKit | Its own capability and usage descriptions for read and write. People can say yes to some types and no to others, and you can't tell which reads were refused. |
| Walking, driving, still | Core Motion's activity | Motion & Fitness permission. It's a guess, and it flickers: smooth it before showing it. |
| Raw shaking, at many readings a second | Core Motion's accelerometer | Battery; and the Simulator has no motion at all. |
| Where you are | Core Location | Ask for "While Using" unless you truly need "Always". People notice the location arrow. |

Prefer the least revealing source that does the job. If it can work without location, it should; it's a selling point.

## The gotchas

- The Simulator can't test any of this honestly. Use a real phone and real walks or drives.
- Record raw readings in debug builds to check your rules against what really happened, and keep that out of Release.

## Homework

Apple Developer Documentation: Protecting the user's privacy. A reading, about 15 minutes.
