# Side trip: Charging for it

Subscriptions and one-off purchases of something used inside the app: a feature, content, a subscription. A real thing or a service, like flowers or a haircut, doesn't use StoreKit.

## Ask

- One price to unlock, or a subscription? What's free?
- Should a family share one purchase?

## What it takes

- StoreKit 2, with products set up in App Store Connect and a StoreKit configuration file to test in Xcode.
- A way to restore purchases, usually a Restore Purchases button, that calls `AppStore.sync()` only when the person taps it.
- The Paid Apps agreement, tax and banking forms in App Store Connect before anything can be sold.

## The gotchas

- Unlock features from the current entitlement, checked at launch, not from a flag you saved once.
- Listen for `Transaction.updates` while the app runs: purchases can finish late (pending, Ask to Buy), be refunded or expire. Finish each verified transaction.
- Family Sharing is a per-product switch you can't turn off later.
- Review needs to see what the purchase unlocks; describe it in the review notes.

## Homework

Apple Developer Documentation: In-App Purchase. A reading, about 15 minutes.
