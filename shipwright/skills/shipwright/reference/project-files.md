# The project's special files

Open this when a person meets one of these files, or when code you're about to write needs one changed. One line each, plain words first. The rule for all of them: change them through Xcode's own screens, never by editing the text by hand, and build afterwards to check. One bad hand edit can stop the whole project opening.

| File | In plain words | Where to change it in Xcode | The gotcha |
| --- | --- | --- | --- |
| `YourApp.xcodeproj` (with `project.pbxproj` inside) | The recipe: every file, target and setting in the project | Select the project at the top of the Project navigator (⌘1) | Never edit it by hand, and never let an assistant rewrite it as text. If it won't open, go back to the last save point (stop 4's Git section). |
| `Info.plist`, or the target's Info tab | The app's ID card: its name, version, and the sentence shown when it asks for a permission | The target's Info tab | Newer projects keep most of this in the Info tab and Build Settings, with no file to see. A permission without its sentence crashes the app the moment it asks. |
| `YourApp.entitlements` | The list of special powers Apple has allowed: iCloud, App Groups, push | Signing & Capabilities, + Capability | Xcode creates and updates it when you add a capability. Each target that needs a power has its own. |
| `PrivacyInfo.xcprivacy` | The privacy manifest: what the app collects, and why it uses certain APIs | File › New › File, App Privacy | Needed if the app or a package uses an API Apple asks you to give a reason for. Stop 8 checks it. |
| `Assets.xcassets` | The app's pictures, icon and named colours | Click it in the Project navigator | Add images by dragging them in. The app icon has its own slot. |
| `Package.resolved` | The exact versions of the packages the app uses | Updated by File › Packages | Include it in save points, so the app builds the same way tomorrow. |
| Schemes (`.xcscheme`) | Which target to run, and how: Debug or Release, tests, options | Product › Scheme › Edit Scheme | Tick "Shared" for a scheme others, or a build server, need to see. |
| `.storekit` | Test products for in-app purchase, without App Store Connect | File › New › File, StoreKit Configuration | Only on the [StoreKit side trip](../side-trips/storekit.md), and only for testing. |
| `.xcconfig` | Build settings kept as a text file, shared between targets | Build Settings, or a configuration's file in the project's Info tab | Later, not now. Most people never need one. |

## How the skill behaves here

- Say which file a change touches before making it, and where in Xcode to see it.
- Prefer Xcode's own screens over editing files. If a tool must change one of these files, keep a save point first, change as little as possible, and build straight after.
- `xcuserdata` folders hold each person's own window layout and breakpoints. They're harmless, and needn't be in save points.
