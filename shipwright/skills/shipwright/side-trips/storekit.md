# Side trip: Charging for it

Subscriptions and one-off purchases.

## Ask

- One price to unlock, or a subscription? What's free?
- Should a family share one purchase?

## What it takes

- StoreKit 2, with products set up in App Store Connect and a StoreKit configuration file to test in Xcode.
- A Restore Purchases button: Review requires it.
- The Paid Apps agreement, tax and banking forms in App Store Connect before anything can be sold.

## The gotchas

- Unlock features from the current entitlement, checked at launch, not from a flag you saved once.
- Family Sharing is a per-product switch you can't turn off later.
- Review needs to see what the purchase unlocks; describe it in the review notes.

## Homework

Apple Developer Documentation: In-App Purchase. A reading, about 15 minutes.
