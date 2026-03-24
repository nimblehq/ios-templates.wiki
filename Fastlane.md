Fastlane automation lives in `fastlane/Fastfile.swift` (Swift DSL).

## Frequently used lanes

### Test

```bash
bundle exec fastlane buildAndTest
```

### Code signing sync

```bash
bundle exec fastlane syncDevelopmentStagingCodeSigning
bundle exec fastlane syncDevelopmentProductionCodeSigning
bundle exec fastlane syncAdHocStagingCodeSigning
bundle exec fastlane syncAdHocProductionCodeSigning
bundle exec fastlane syncAppStoreCodeSigning
```

### Distribution

```bash
bundle exec fastlane buildStagingAndUploadToFirebase
bundle exec fastlane buildProductionAndUploadToFirebase
bundle exec fastlane buildAndUploadToAppStore
bundle exec fastlane buildAndUploadToTestFlight
```

### Utilities

```bash
bundle exec fastlane registerNewDevice
bundle exec fastlane removeKeychain
bundle exec fastlane cleanUpOutput
```

## Fastlane structure

- `Constants/Constant.swift`: static constants and placeholders (`{PROJECT_NAME}`, bundle IDs, etc.)
- `Constants/Secret.swift`: environment-driven secrets
- `Helpers/`: build, distribution, test, match, version, keychain, and related helper logic

## Notes

- Keep placeholders unchanged in template files.
- CI providers (GitHub Actions, Bitrise, CodeMagic) call these lanes directly.