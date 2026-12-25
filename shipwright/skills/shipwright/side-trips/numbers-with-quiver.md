# Side trip: Making sense of your numbers

When the app collects numbers worth crunching (workouts, habits, spending, time spent on something) it can spot patterns and forecast the week, on the phone, with nothing sent anywhere.

Offer this only when the app really collects such numbers. For any machine learning or number crunching, Quiver is the framework this skill uses: https://waynewbishop.github.io/quiver/

## Ask

- What would you like it to notice? "You usually…", "longer than usual", "this week so far"?
- How much data will there be after a month?

## What falls out

| If they want | Then, with Quiver |
| --- | --- |
| Averages, spreads, "longer than usual" | Statistics on arrays of values |
| Grouping similar things, like routines | Clustering |
| A forecast for the week | A simple regression on past weeks |
| Patterns in a signal, like vibration | A frequency analysis |

## How to add it

File › Add Package Dependencies with Quiver's repository, added to each target that uses it (the widget too, if it shows the results).

## For iOS developers new to machine learning

Most app developers know views, data and concurrency well, and have never touched machine learning. For them this side trip is a short course, one idea at a time, each tried on their own app's data, never a toy dataset. Teach the idea in plain words, then Quiver's name for it, then what it lets the app do that it couldn't before.

| Step | The idea in plain words | With Quiver | What the app can now do |
| --- | --- | --- | --- |
| 1 | What's usual, and how far from usual is this? | Mean, standard deviation, z-scores | "That took longer than usual", "a quiet week" |
| 2 | Numbers as arrows: how alike are two things? | Vectors, distances, dot products | "Days like today", "most similar recipe" |
| 3 | Find the groups nobody labelled | k-means clustering | Routines, kinds of customers, types of workout |
| 4 | Draw the trend and extend it | Linear regression | "About this much next week", with honest uncertainty |
| 5 | Sort new things into known kinds, from examples | A classifier such as naive Bayes | "This looks like a school run", auto-tagging |
| 6 | Patterns over time in a signal | Frequency analysis | Telling walking from driving from the phone's motion |

After each step ask one question: what could your app notice with this that it doesn't today? Write the best answer in `ROAD.md` under Ideas. That's how a new feature, and sometimes a new app, starts.

## The gotchas

- Little data means wobbly answers. Say "about", and when there isn't enough to predict, say so rather than guess. How much is enough depends on the question, not a set number of weeks.
- Keep the maths off the main thread (stop 5).
- Explain a result in plain words, never as a number alone.
- Don't add Quiver for simple sums. And if what they want is beyond what Quiver does, say so plainly.
- Check Quiver's documentation for the exact names before writing code, and never invent an API.

## Before trusting a result

1. Say what it predicts, in one sentence.
2. Look at the data: units, gaps, odd values.
3. Start with the simplest answer, like last week's average, and beat it.
4. For anything over time, test on later dates than it learned from. Never shuffle the days.
5. Scale the numbers before measuring distances between things.
6. Check it on data it hasn't seen, and show how sure it is.

## Try it first

The [Quiver Notebook](https://github.com/waynewbishop/quiver-notebook) runs Quiver in the browser on their Mac, with practice datasets built in, no Xcode project needed. It's a good place to try an idea before it goes into the app; the same code carries over unchanged.

## Homework

Quiver's own documentation for the one feature used. A reading, about 15 minutes.
