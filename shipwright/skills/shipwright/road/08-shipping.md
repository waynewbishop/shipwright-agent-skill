# Stop 8: Shipping

Review reads your privacy answers against your code. Expect one rejection; the skill helps answer it.

## Ask

- Free or paid? And what are people paying for? Something used inside the app, like a feature, content or a subscription: that's an in-app purchase, the [StoreKit side trip](../side-trips/storekit.md). A real thing or a service, like flowers or a haircut: that's not an in-app purchase, so take payment the usual way (a website, a card form, Apple Pay), never StoreKit. Or a price to download the app itself.
- What does it collect about people, and does any of it leave the phone?
- What will the screenshots show? Which three moments sell it?
- What's the support address people can write to?

## Before App Store Connect

1. Draft the support page and the privacy policy from what the app really does ([documents.md](../reference/documents.md)). Both need a public web address, and the privacy policy needs a link inside the app too.
2. Check every permission's usage description reads well to a stranger.
3. Test the Release build on a real phone.
4. Bump the version and build number.
5. A privacy manifest (`PrivacyInfo.xcprivacy`) if the app or any package uses an API Apple asks you to give a reason for. Check Apple's current list.
6. If people can create an account: they must be able to delete it inside the app, and Review needs a demo account to sign in with.
7. Check the age rating questions and the app's metadata against Apple's current requirements.

## In App Store Connect

| Step | The gotcha |
| --- | --- |
| Create the app record with the bundle ID from stop 4 | The bundle ID and the app's primary language can't change later. |
| Privacy "nutrition" labels | Answer from the code, not from hope. "Collected" means it leaves the phone: data read and kept only on the phone isn't collected, though it still needs its usage description. Check what each package sends too. |
| Screenshots: design them first, see [designs.md](../reference/designs.md) | Required sizes change; use the current list in App Store Connect. Real screens, no fake reviews. |
| Archive and upload from Xcode (Product › Archive) | Signing errors here usually mean a capability on one target and not another. |
| Submit for review | Describe anything a reviewer can't see on their own, like a feature that needs a real drive or a real workout. |

## When it's rejected

Read the guideline number. Most first rejections are about missing information, privacy answers that don't match the code, or a broken link. Reply in Resolution Center plainly, fix what's real, and resubmit. The skill drafts the reply with them.

## Done when

The app is live, and `README.md`, `DECISIONS.md`, the support page and the privacy policy all match what shipped.

## Homework

App Store Review Guidelines. A reading, about 15 minutes, before submitting.
