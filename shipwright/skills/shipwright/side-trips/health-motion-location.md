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
- Start with made-up readings in tests. If raw readings are needed to check the rules against a real walk or drive, record only what's needed, in debug builds only, kept on the phone for a few days, and never share the file without asking. Keep it out of Release.
- Plan for permission refused, approximate location, readings that are late or missing, and iOS pausing the app in the background. The app should still say something useful.
- With HealthKit, no data doesn't prove they said no. With motion activity, read its confidence: it guesses, and sometimes wrongly.

## Homework

Apple Developer Documentation: Protecting the user's privacy. A reading, about 15 minutes.
