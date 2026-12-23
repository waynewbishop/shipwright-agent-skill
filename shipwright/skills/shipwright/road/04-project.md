# Stop 4: The project and its permissions

The plumbing nobody teaches and AI quietly assumes. Code can be perfect and still fail because a switch in the project was never turned on.

## Ask

- Does it need your location, motion, photos, camera, contacts, health, or to send alerts?
- For each one: why, in one sentence a stranger would accept?
- Will it have widgets, a Watch app, or other pieces later?
- What's your name or company, for the app's ID?

## The pieces, plain words first

| Apple calls it | In plain words | Where in Xcode | The gotcha |
| --- | --- | --- | --- |
| The project file | The recipe: which files go in, with which settings | The `.xcodeproj`, top of the Project navigator (⌘1) | Never edit it by hand. Folders Xcode keeps in step with the disk clash far less. |
| Targets | Each thing you build: the app, its widgets, its tests, a Watch app | Select the project; targets are listed on the left | A file only reaches the targets it belongs to. "Cannot find in scope" in the widget? Check target membership. |
| Schemes and configurations | Which target to run, and how: Debug while building, Release for the App Store | The scheme menu beside Run; Product › Scheme › Edit Scheme | Code inside `#if DEBUG` is left out of Release. Test the Release build before shipping. |
| Info.plist | The app's ID card: name, version, and the sentence shown when asking permission | The target's Info tab | Ask for a permission without its usage description and the app crashes the moment it asks. |
| Capabilities and entitlements | Special powers Apple must allow: App Groups, iCloud, push | Signing & Capabilities, + Capability | Each target that needs one turns it on. App and widgets need the same App Group, spelled the same. |
| Signing | Apple's proof the app is yours: your team and a unique app ID | Signing & Capabilities: Team, Bundle Identifier | The bundle ID is forever once you ship. Choose it like a domain: com.yourname.appname. |
| Packages | Code someone else wrote that your app uses ([what a framework is](../reference/frameworks.md)) | File › Add Package Dependencies, then choose targets | Added to the app but not the widget? The widget won't build. |
| Build settings | The fine print: oldest iOS, Swift version, how strict the compiler is | Build Settings tab; search, don't scroll | Swift 6 checks threads strictly. Main-actor warnings are lessons: stop 5 explains them. |

## How the skill behaves here

Before writing any code that needs a capability, a usage description or a package, say so and where to click. A new target comes with a checklist: membership, App Group, packages.

## Done when

Every permission has its usage description, the bundle ID is chosen and written in `DECISIONS.md`, and the app builds and runs in both Debug and Release on a phone.

## Homework

Apple Developer Documentation: Adding capabilities to your app. A reading, about 15 minutes.
