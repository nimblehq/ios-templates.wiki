This page tracks the current dependency setup for the template.

## Dependency management

- **App/runtime dependencies**: Swift Package Manager only
- **Project generation**: Tuist (`Project.swift` + root `Package.swift`)
- **Ruby tooling**: Bundler (`Gemfile`)

## Key runtime libraries

- [Alamofire](https://github.com/Alamofire/Alamofire)
- [JSONMapper](https://github.com/nimblehq/JSONMapper)
- [Kingfisher](https://github.com/onevcat/Kingfisher)
- [KeychainAccess](https://github.com/kishikawakatsumi/KeychainAccess)
- [Firebase iOS SDK](https://github.com/firebase/firebase-ios-sdk)
- [Factory](https://github.com/hmlongco/Factory)
- [NimbleExtension](https://github.com/nimblehq/NimbleExtension)

## Test libraries

- [Quick](https://github.com/Quick/Quick)
- [Nimble](https://github.com/Quick/Nimble)
- [OHHTTPStubs](https://github.com/AliSoftware/OHHTTPStubs)

## Tooling

- [Fastlane](https://fastlane.tools/) (Swift DSL)
- [SwiftLint](https://github.com/realm/SwiftLint)
- [SwiftFormat](https://github.com/nicklockwood/SwiftFormat)
- [Danger](https://danger.systems/)
- [xcov](https://github.com/fastlane-community/xcov)
- [Arkana](https://github.com/rogerluan/arkana)
- [xcbeautify](https://github.com/cpisciotta/xcbeautify)

## Notes

- The template is SwiftUI-only.
- CocoaPods is no longer part of the default setup.
- `Project.swift` and root `Package.swift` must stay in sync for Tuist package resolution.
