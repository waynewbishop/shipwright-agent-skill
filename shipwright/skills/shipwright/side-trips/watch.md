# Side trip: Apple Watch

Glances and taps from the wrist.

## Ask

- What would you check on your wrist without taking out your phone?
- Does the watch need to work without the phone nearby?

## What it takes

- A watchOS target in the same project, with its own SwiftUI views.
- Sharing data: Watch Connectivity to send it from the phone, or the same iCloud data on both.
- Complications are widgets on the watch face: WidgetKit again.

## The gotchas

- The watch is not a small phone. One glance, one or two taps.
- Watch Connectivity only works when both apps can talk; design for the watch being out of date.

## Homework

Human Interface Guidelines: Designing for watchOS. A reading, about 15 minutes.
