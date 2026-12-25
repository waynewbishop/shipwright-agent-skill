# See it before you build it

People judge an app by looking at it, and changing a design is far cheaper than changing code. So nothing major is built until the person has seen it and said go ahead.

## What needs a design

- A new screen, or a big change to one.
- A new flow: how you get from one screen to the next, and back.
- A widget, at each size it comes in; a Live Activity; a watch screen.
- What people see after a task finishes, such as a summary.
- The App Store screenshots.

Small fixes, wording and colour tweaks don't need one; show the change after.

## Showing it

**Where the tool can make a visual artifact or canvas** (Claude's artifacts and design canvases, for example): draw the screens there. Use real-looking content in the person's words, never lorem ipsum, at phone size, side by side when it's a flow. Share it and wait.

**Anywhere else** (Codex, a terminal): write one self-contained HTML file per design into `design/` in their project, named for what it shows, such as `design/02-screens.html` or `design/widget-sizes.html`. No external scripts or frameworks: inline styles, system fonts, phone-sized frames. Tell them the path and to open it in a browser. Keeping these in the project is a bonus: they're still there in six months.

Either way:

1. Say in one line what the design shows and what it leaves out.
2. Take their changes and show it again. Don't start the code on "looks fine, but…".
3. When they say go ahead, log it in `ROAD.md` under Designs: the date, what, where, approved.
4. Build what was approved. If the code has to differ, say so and show the change.

## Keep it honest

Draw what the app will really do, with Apple's real controls (tab bars, sheets, lists), so nothing in the design is impossible to build. Draw bars, buttons and Lock Screen cards as Liquid Glass over real content, as the phone will show them, not as solid blocks of colour, and check the main number still reads over a busy background. Don't copy another company's app.
