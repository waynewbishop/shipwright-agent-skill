# Side trip: Sync across devices

The same data on an iPhone and an iPad, or shared with family.

## Ask

- Same person, several devices? Or several people?
- What happens if both change the same thing while offline?

## What it takes

- SwiftData or Core Data with CloudKit for the same person's devices: the iCloud capability with CloudKit and a container, plus Background Modes › Remote notifications.
- Before shipping, deploy the CloudKit schema from Development to Production in the CloudKit Console.
- Sharing with other people is a different design, not a switch: CloudKit sharing, a bigger job. Check the chosen data framework supports the sharing they want before picking it, and make sure version one needs it.
- Keep a local-only choice: the app should still work with no iCloud account.

## The gotchas

- CloudKit models need every property optional or with a default, and no unique constraints.
- Sync is eventual: data arrives late, sometimes in a different order. Never assume it's there yet.
- Test with two real devices signed in to the same account, and with one offline.
- Plan for signed out, a different account, and duplicates after both devices add the same thing.

## Homework

Apple Developer Documentation: Syncing model data across a person's devices. A reading, about 15 minutes.
