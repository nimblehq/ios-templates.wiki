## Deliverable Configurations

Delivery settings are now managed in Swift files, not Ruby constants.

## Current source files

- `fastlane/Constants/Constant.swift`
- `fastlane/Constants/Secret.swift`

## What is configured there

- Firebase app IDs and tester groups
- App Store/TestFlight related values
- Match/signing defaults
- Project placeholders (`{PROJECT_NAME}`, bundle IDs)

## Template generator behavior

During setup, the generator may prompt to open `fastlane/Constants/Constant.swift` so developers can fill project-specific values.

## Notes

- `DeliverableConstants.rb` is obsolete and no longer part of the current template flow.
