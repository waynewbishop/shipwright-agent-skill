# Stop 7: Testing

AI changes code fast, which makes it easy to break yesterday's work without noticing. Tests are the safety net. Start with the plain question: what would embarrass you if it broke?

## The idea first

- A test is a tiny program that uses your app's code and checks the answer is what you expect. It runs in seconds, as often as you like.
- A unit test checks one small piece on its own: no screens, no tapping, just the logic.
- Tests also write down what the app is meant to do, in a form that checks itself.

## Three kinds, from small to whole

| Kind | What | Use |
| --- | --- | --- |
| Unit tests | One piece of logic | Most of your tests. Swift Testing. |
| UI tests | A robot taps through the app | Only the main paths; slower. XCTest. |
| Real people, real phones | Your phone, then TestFlight | What no test can fake: motion, battery, a cold day. |

## Swift Testing or XCTest?

Both live in the same test target. New tests use Swift Testing: plain `@Test` functions with a readable name, one `#expect` for everything, `@Test(arguments:)` for many inputs, run in parallel. XCTest stays for UI tests, performance tests and older suites. No rush to rewrite old ones.

```swift
import Testing

@Test("A pause doesn't count")
func pauseIsLeftOut() {
    // An illustration: sampleSession stands for a test helper in their project.
    let session = sampleSession(minutes: 55, paused: 6)
    #expect(session.counted == 49 * 60)
}
```

## Finding your way in Xcode

- Add tests: File › New › Target › Unit Testing Bundle, testing system Swift Testing.
- See them all: the Test navigator, ⌘6. Run one: the diamond beside it. Run all: ⌘U.
- Read a failure: the red line shows the values it got; the full run is in the Report navigator, ⌘9.
- Code coverage: switch it on in the scheme's test options.

## The gotchas

- "1200.0 is not equal to 1200": times are decimals with tiny rounding errors. Compare within a tolerance, `abs(a - b) < 0.001`.
- The Simulator lies: no real motion, no real background, no real performance. Test on a phone.
- Tests that depend on today's date break tomorrow. Pass the date and time zone in.
- Tests that run in parallel mustn't share a saved file or other global state. Give each its own.
- Test the unhappy paths too: permission said no, nothing saved yet, a file that won't load, no network.
- Check it for everyone: VoiceOver reads every button, the largest text size still fits, colours have enough contrast, and Reduce Motion is respected.
- Only call a test passed if it ran. If you can't run it, say so.

## Done when

The things that would embarrass them have tests, `⌘U` is green, and the app has run on a real phone. If it's going to the App Store, it's on TestFlight with at least one other person trying it; if it's only for their own phone, their phone is enough.

## Homework

Apple Developer Documentation: Swift Testing. A reading, about 15 minutes.
