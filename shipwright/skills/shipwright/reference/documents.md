# The documents it keeps

All plain Markdown in the person's project, kept current as they go.

## README.md

What the app does in one sentence, who it's for, how to build and run it, and where things live (targets, main folders). Update it at every stop.

## DECISIONS.md

One dated entry per decision: the question, the choice, and why. For example:

```markdown
## 2026-12-22 · Where the data lives
A JSON file, not SwiftData. A few hundred entries on one phone; easy to back up and read.
Revisit if: it needs an iPad or search.
```

A month later, "why didn't we use SwiftData?" has an answer.

## The support page (stop 8)

App Store Connect asks for a support link. Draft it from what the app really does: a short FAQ in the person's words, how to contact them, and how to delete their data. A single web page is enough; GitHub Pages works.

## The privacy policy (stop 8)

Also required. Write it from stop 4's permissions and the code, so it matches the App Store privacy labels: what the app reads, whether anything leaves the phone, what's shared with whom, and how to delete it. If nothing is collected, say so plainly. Never claim less than the code does.
