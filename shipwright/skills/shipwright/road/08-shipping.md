# Stop 8: Shipping

Review reads your privacy answers against your code. Expect one rejection; the skill helps answer it.

## Ask

- Free or paid? A subscription, or one price? (Paid: the [StoreKit side trip](../side-trips/storekit.md).)
- What does it collect about people, and does any of it leave the phone?
- What will the screenshots show? Which three moments sell it?
- What's the support address people can write to?

## Before App Store Connect

1. Draft the support page and the privacy policy from what the app really does ([documents.md](../reference/documents.md)). Both need a public web address.
2. Check every permission's usage description reads well to a stranger.
3. Test the Release build on a real phone.
4. Bump the version and build number.

## In App Store Connect

| Step | The gotcha |
| --- | --- |
| Create the app record with the bundle ID from stop 4 | The bundle ID and the app's primary language can't change later. |
| Privacy "nutrition" labels | Answer from the code, not from hope. If it reads motion or health, say so. |
| Screenshots: design them first, see [designs.md](../reference/designs.md) | Required sizes change; use the current list in App Store Connect. Real screens, no fake reviews. |
| Archive and upload from Xcode (Product › Archive) | Signing errors here usually mean a capability on one target and not another. |
| Submit for review | Describe anything a reviewer can't see on their own, like a feature that needs a real drive or a real workout. |

## When it's rejected

Read the guideline number. Most first rejections are about missing information, privacy answers that don't match the code, or a broken link. Reply in Resolution Center plainly, fix what's real, and resubmit. The skill drafts the reply with them.

## Done when

The app is live, and `README.md`, `DECISIONS.md`, the support page and the privacy policy all match what shipped.

## Homework

App Store Review Guidelines. A reading, about 15 minutes, before submitting.
