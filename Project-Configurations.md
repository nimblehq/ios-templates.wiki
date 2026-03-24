This page describes the build configurations used by the current template.

## Targets and schemes

Default targets:

- `{PROJECT_NAME}`
- `{PROJECT_NAME}Tests`
- `{PROJECT_NAME}KIFUITests`

Default schemes:

- `{PROJECT_NAME}` (Production)
- `{PROJECT_NAME} Staging`

## Build configurations

The template provides four build configurations:

- `Debug Staging`
- `Release Staging`
- `Debug Production`
- `Release Production`

These are defined through Tuist helpers in `Tuist/ProjectDescriptionHelpers/`.

## Compilation conditions

The standard compilation conditions are:

- `DEBUG`
- `STAGING`
- `PRODUCTION`

| Build Configuration | DEBUG | STAGING | PRODUCTION |
|---|---|---|---|
| Debug Staging | yes | yes | no |
| Release Staging | no | yes | no |
| Debug Production | yes | no | yes |
| Release Production | no | no | yes |

## XCConfig usage

Environment-specific values (bundle IDs, display names, provisioning-related values, etc.) should be defined in xcconfig files under:

- `{PROJECT_NAME}/Configurations/XCConfigs/`

## dSYM and release artifacts

- Release builds generate dSYM artifacts for symbolication.
- CI/Fastlane upload dSYM files where needed (for example Crashlytics flows).

## Bitcode

Bitcode is not used in the template (aligned with current Xcode/App Store behavior).
