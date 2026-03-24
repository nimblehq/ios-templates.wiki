## Requirements

- Xcode `16+`
- Ruby `3.1.2+`
- [mise](https://mise.jdx.dev/) for tool version management (`tuist`, `xcbeautify`)

## Use the template

1. Create a repository from this template.
2. Clone your new repository.
3. Install required tools and gems:

```bash
mise install
bundle install
```

4. Generate your project:

```bash
swift run --package-path Scripts/Swift/iOSTemplateMaker iOSTemplateMaker make \
  --bundle-id-production com.example.app \
  --bundle-id-staging com.example.app.staging \
  --project-name YourProjectName
```

The setup command substitutes placeholders, runs `tuist generate`, installs dependencies, and opens the project automatically.

## CLI options

All options are optional and will be prompted if not provided.

- `--bundle-id-production`: bundle identifier for Production (example: `co.nimblehq.project`)
- `--bundle-id-staging`: bundle identifier for Staging (example: `co.nimblehq.project.staging`)
- `--project-name`: project name (example: `ProjectName`)
- `--minimum-version`: minimum iOS version (example: `14.0`)

## Notes

- The template is **SwiftUI-only**.
- UIKit selection is no longer supported in the generator.
