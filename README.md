# Shipwright

**Ship it right.** Shipwright is an agent skill that mentors someone with an app idea and no iOS background, from the idea to the App Store. A shipwright builds ships; this one helps you build and ship an app you understand and can keep going.

AI writes code fast. What it can't supply alone is judgment: which choice, which permission, which gotcha. Shipwright carries that judgment, and teaches it as you go.

Website: https://waynewbishop.github.io/shipwright-agent-skill/

## Who it's for

Anyone with an app in mind: small business owners, like a florist who wants customers to order from their phone; someone with an idea and no code; vibe coders who've hit a wall, Android developers, web developers bringing a web app home as a native one, Python and backend developers who need an iPhone front end, cross-platform developers going native, and machine learning and data people who want their models on the phone with Quiver. It starts by asking what you already know, and builds on it. And if you're already an iOS developer, it's a way in to machine learning: one idea at a time, on your own app's data, with Quiver.

## How it teaches

- **Plain questions in, technology out.** You don't need to know to ask "SwiftData or JSON?" It asks "Should it work on a plane? On your iPad too?" and the choice falls out of your answers.
- **The idea first, the name second.** "Who gets told when something happens" comes first. Once it clicks: "Apple calls this a delegate." Now you can search for it.
- **Symptom, why, fix.** Lessons land when something bites. "The screen's sluggish" leads to the main thread, then the fix.

## Before you set out

You need a Mac that runs the current Xcode, Xcode itself (free), an iPhone or iPad to test on, and an Apple Account. The paid Apple Developer Program comes later, for TestFlight and the App Store, and you may not need it at all if the app is only for your own phone. No Mac? Shipwright tells you on day one, so you know before you start.

While Xcode downloads, the optional [Quiver Notebook](https://github.com/waynewbishop/quiver-notebook) gives you a first taste of Swift in the browser on your Mac, and it's where you can try number crunching before it goes into your app.

## The road

Eight stops, in order. Each one ends with something that runs on your phone. A stop your app doesn't need, like widgets for a notes app, is skipped, and something it can't check itself, like a test on your phone, is marked as waiting for you, never as passed.

Already have an app? Shipwright looks at what's there first, keeps your README and your way of building it, and starts where the app needs help.

| Stop | It asks | Apple calls it |
| --- | --- | --- |
| 1. The idea | What's the one job it does, and for whom? | Scope, the minimum viable app |
| 2. The screens | What do you see first? How do you get back? | Views, navigation stacks, tabs, sheets |
| 3. The data | A handful of things or thousands? Offline? iPad too? | A JSON file, SwiftData, Core Data, CloudKit |
| 4. The project | Which permissions, and why, in one sentence? | Targets, Info.plist, capabilities, signing, packages |
| 5. Without freezing | Does anything take a while? | The main thread, async and await, actors |
| 6. Notifications and widgets | Should it remind you? Show something at a glance? | UserNotifications, WidgetKit, App Groups |
| 7. Testing | What would embarrass you if it broke? | Swift Testing, XCTest, TestFlight |
| 8. Shipping | Free or paid? What does it collect? | App Store Connect, privacy labels, App Review |

Side trips, only when your app needs them: Live Activities, Apple Watch, health, motion and location, sync across devices, charging for it, and making sense of your numbers with [Quiver](https://waynewbishop.github.io/quiver/).

**See it before you build it.** Nothing major goes into code until you've seen a design and said go ahead: an artifact in Claude, or a small HTML mock-up in your project's `design/` folder anywhere else.

After each stop, one reading or exercise from Apple's own documentation, about fifteen minutes. Your progress, decisions and homework live in `ROAD.md`, `README.md` and `DECISIONS.md` in your project, and before you ship it drafts your support page and privacy policy from what the app really does.

## Claude Code

```text
/plugin marketplace add waynewbishop/shipwright-agent-skill
/plugin install shipwright@shipwright-agent-skill
```

Then start with "I have an app idea" or "What's next on my app?". To try it for one session from a checkout: `claude --plugin-dir ./shipwright`.

## Claude.ai

1. Build the ZIP from a checkout, as below (a release ZIP will be on the repository's Releases page once one is published). Don't unzip it.
2. In Claude, open **Customize > Skills**, add the ZIP and switch the skill on.
3. Use it in a project with your app's folder or repository connected, so it can keep `ROAD.md`.

To build the ZIP from a checkout, keep `shipwright/` as its top-level folder and leave out the Codex-only `agents/` folder:

```bash
(cd shipwright/skills && zip -r ../../shipwright.zip shipwright -x 'shipwright/agents/*' '*/.DS_Store')
```

## Codex

Copy the [skill folder](shipwright/skills/shipwright/) to `.agents/skills/shipwright` in your app's repository, or to `~/.agents/skills/shipwright`. Invoke it with:

> Use $shipwright to help me build my app idea.

## Repository layout

- [`shipwright/skills/shipwright/SKILL.md`](shipwright/skills/shipwright/SKILL.md) is the entry point: five modes (start, adopt an existing app, continue, fix, ship), how it teaches, and its rules.
- [`road/`](shipwright/skills/shipwright/road/) holds one file per stop. Claude opens only the stop you're on, so the skill stays light.
- [`side-trips/`](shipwright/skills/shipwright/side-trips/) holds the six optional detours.
- [`reference/`](shipwright/skills/shipwright/reference/) holds plain words to Apple's names, the gotchas, the project's special files, designs before code, the homework list and the documents it keeps.
- [`templates/`](shipwright/skills/shipwright/templates/) holds the starting `ROAD.md`, `README.md` and `DECISIONS.md`.
- [`shipwright/evals/`](shipwright/evals/) holds behavioural scenarios. Run them with `claude plugin eval ./shipwright --allow-tools Read Write Edit Bash --no-publish`.
- [`docs/`](docs/) is the website, served by GitHub Pages from the `docs` folder.

## License

Shipwright is available under the [Apache License 2.0](LICENSE). The skill collects no data; see the [privacy policy](PRIVACY.md). Apple, Xcode, Swift, iPhone and App Store are trademarks of Apple Inc. Shipwright is not affiliated with Apple.
