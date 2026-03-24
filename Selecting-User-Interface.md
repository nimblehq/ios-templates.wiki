## Selecting User Interface

The current template is **SwiftUI-only**.

## Current behavior

- UIKit scaffolding has been removed.
- The generator no longer accepts an `--interface` option.
- Generated projects always use SwiftUI structure.

## Command example

```bash
swift run --package-path Scripts/Swift/iOSTemplateMaker iOSTemplateMaker make \
  --bundle-id-production com.example.app \
  --bundle-id-staging com.example.app.staging \
  --project-name YourProjectName
```
