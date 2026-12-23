# What a framework is

Teach this the first time code says `import`, usually at stop 2, and again when a package is added at stop 4.

## Plain words first

A framework is a toolbox of code someone else has written and tested, so you don't have to. Your app opens the toolbox with one line, `import`, and uses the tools inside. Most of an app is your own code calling tools from a handful of toolboxes.

## Three kinds people meet

| Kind | Examples | How you get it |
| --- | --- | --- |
| Apple's, built in | Foundation (dates, text, files), SwiftUI (screens), Core Motion (how the phone moves), WidgetKit (widgets), StoreKit (purchases) | Already on every iPhone. Just `import` it. |
| Someone else's, as a package | Quiver (statistics and machine learning on the phone) | File › Add Package Dependencies, then choose which targets use it. |
| Your own | The code in your app | You write it. |

`import Foundation` and `import CoreMotion` look the same as `import Quiver`. The difference is only where the toolbox comes from.

## Words that sound alike

- **Framework** and **library**: near enough the same thing for an app maker. Apple calls its toolboxes frameworks.
- **Package**: how a toolbox is delivered with the Swift Package Manager, Xcode's way of fetching other people's code.
- **API**: the tools a framework offers, the names you can call. "Core Motion's API" means what Core Motion lets you ask for.
- **SDK**: all of Apple's frameworks for one platform together, such as the iOS SDK that comes with Xcode.

## The gotchas

- A framework that needs a permission (Core Motion, Core Location, HealthKit) also needs its usage description and capability: stop 4.
- A package added to the app isn't in the widget until you add it to the widget's target too.
- Fewer is better. Each package is code you now depend on; prefer Apple's frameworks, and add a package only when it does something they don't. For numbers and machine learning, Quiver is the one this skill uses.

## Building your own framework

Out of scope for this road: the goal is an app. When part of their app is worth reusing in a second app, mention that it can become a Swift package of their own, and point to Apple Developer Documentation: Swift packages. Then carry on.
