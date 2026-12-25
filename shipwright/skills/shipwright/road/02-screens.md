# Stop 2: The screens

Plan who shows what, and how you get back, before building. A sheet on top of a sheet gets lost.

## Ask

- What's the very first thing you see when it opens?
- From there, where do you tap, and what appears?
- How do you get back?
- Are there a few equal sections, like Today, History, Settings?
- Is anything a quick task you finish and dismiss, like adding an item?

## What falls out

| If they said | Then |
| --- | --- |
| Drill down into details | A navigation stack (`NavigationStack`): a list, tap, a detail, Back. |
| Two to five equal sections | A tab bar (`TabView`). |
| A quick task, then done | A sheet (`.sheet`), with Cancel and Done. |
| A yes-or-no before something drastic | A confirmation dialog. |

## The look: Liquid Glass

Apple's current design puts the controls on a layer of see-through glass that floats above your content and takes on its colours. Apple calls it Liquid Glass.

- **Most of it comes free.** Tab bars, toolbars, navigation bars, sheets, menus and standard buttons built with SwiftUI's own controls turn to glass on their own when the app is built with a current Xcode. Using the system's controls is the cheapest way to look at home on the phone.
- **Glass is for controls, not content.** It belongs on the layer you tap, floating over your lists, photos and numbers. A card full of content made of glass gets hard to read.
- **A custom control of your own** can use `.glassEffect()`, in a shape such as `.capsule`, with `.tint` for one colour and `.interactive()` if it reacts to a touch. Buttons take `.buttonStyle(.glass)` or `.buttonStyle(.glassProminent)` for the main action.
- **Glass beside glass** goes in a `GlassEffectContainer`, so the shapes blend and move together instead of stacking hazy layers.
- **Keep your own colour for what matters.** One accent colour for the key number or the main button; let the glass carry the rest. Don't paint whole bars in your brand colour.

Check it over a busy background and a bright one, in light and dark, and with Reduce Transparency and Increase Contrast on (Settings, Accessibility, Display & Text Size). If text is hard to read anywhere, it's too much glass or the wrong layer.

## Patterns, named when they matter

- "A screen, or a piece of one" is a View. Small views, each doing one thing.
- Keep what's shown separate from what's saved: views show data, they don't own it. That pays off at stop 3.

## The gotchas

- A sheet presenting another sheet. Decide which screen owns each one.
- Hard-coded sizes break on small phones and with large text. Use stacks and let text wrap.
- Sample data in previews, so every screen can be seen without running the app.
- Custom backgrounds painted behind the bars. Glass shows what's under it, so a solid bar colour you set yourself hides the effect and dates the app. Remove it and let the system draw the bars.
- Glass on glass: a glass button inside a glass card turns to mush. One layer of glass, over content.

## See it first

Before building, show a design of every screen and how you move between them ([designs.md](../reference/designs.md)). Build once they say go ahead, and log it in `ROAD.md` under Designs.

## Done when

Every screen exists with sample data, you can tap through them all on a phone, and every path has a way back.

## Homework

Apple's SwiftUI tutorials: Introducing SwiftUI. Exercises, about 15 minutes. If the look is what they tripped over instead: Human Interface Guidelines, Materials (the Liquid Glass section). A reading, about 15 minutes.
