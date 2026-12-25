# Before you set out: what you need

Many people own an iPhone but not a Mac. Settle this first, before the idea gets too exciting, so nobody hits a wall later.

## Ask

- Which computer do you have: a Mac, a Windows PC, an iPad, or none?
- Which iPhone or iPad will you test on, and is it on a recent iOS?
- Do you have an Apple Account you use on that phone?
- Are you planning to put it on the App Store, or just on your own phone for now?

## What you need

| What | Why | The gotcha |
| --- | --- | --- |
| A Mac | Xcode, Apple's app for building apps, only runs on a Mac. | Check Xcode's system requirements on Apple's site: the current Xcode needs a recent macOS, so a very old Mac may not run it. An Apple silicon Mac is much quicker. |
| Xcode | Where you write, build, run and test the app. Free from the Mac App Store. | It's a big download that needs tens of gigabytes of free space, and the first launch installs more. Start it the night before. |
| An iPhone or iPad | The Simulator on the Mac is good for screens, but motion, the camera, notifications and real speed need a real device. | Turn on Developer Mode on the phone the first time you run an app from Xcode (Settings › Privacy & Security). |
| An Apple Account | Enough to run your app on your own phone, free. | With a free account the app stops opening after about a week until you run it from Xcode again, and some capabilities aren't available. |
| The Apple Developer Program | Needed for TestFlight and the App Store, and for some capabilities. A yearly membership. | Join when you reach stop 7 or need a capability that requires it, not on day one. Enrolling as a company takes longer and needs a D-U-N-S number. If the app is only for their own phone, they may never need it. |
| The Quiver Notebook (optional) | A Swift editor in the browser on their Mac, with Quiver and practice data built in. A gentle first taste of Swift while Xcode downloads, and the place to try number crunching. [quiver-notebook](https://github.com/waynewbishop/quiver-notebook) | It needs macOS 15 and the Swift 6 toolchain, installed with Homebrew. It's for trying ideas, not for building the app. |

## No Mac?

Then stop here, kindly and plainly: building an iPhone app needs a Mac with Xcode, and there's no way round it. Don't suggest workarounds or other tools. Offer to carry on once they have a Mac, and in the meantime they can think through the idea (stop 1) on paper. Note it in `ROAD.md`.

## Done when

Xcode is installed, a new project runs "Hello" on their own phone, and `ROAD.md` notes their Mac, their test phone and whether they've joined the Developer Program.

## Homework

Apple Developer: Xcode, the overview page and system requirements. A reading, about 10 minutes.
