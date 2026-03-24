# GitHub Actions

The template currently includes the following workflows in `.github/workflows/`:

- `publish_docs_to_wiki.yml`
- `test_upload_build_to_firebase.yml`
- `test_upload_build_to_test_flight.yml`
- `cleanup_cache.yml`

## Workflow summary

### `publish_docs_to_wiki.yml`

- Trigger: push to `main` or `master` when `.github/wiki/**` changes
- Purpose: publish wiki docs to GitHub Wiki
- Secret used: `NIMBLE_DEV_TOKEN`

### `test_upload_build_to_firebase.yml`

- Trigger: `pull_request`
- Purpose: generate a sample app from template, set up Firebase test values, sync signing, build, and upload to Firebase
- Typical secrets:
  - `SSH_PRIVATE_KEY`
  - `MATCH_PASS`
  - `MATCH_REPO`
  - `FIREBASE_GOOGLE_APPLICATION_CREDENTIALS_BASE64`
  - `STAGING_FIREBASE_APP_ID`
  - `TEAM_ID`

### `test_upload_build_to_test_flight.yml`

- Trigger: `workflow_dispatch` (manual)
- Purpose: generate a sample app, set up App Store test values, sync signing, and upload to App Store/TestFlight flow
- Typical secrets:
  - `SSH_PRIVATE_KEY`
  - `MATCH_REPO`
  - `MATCH_PASS`
  - `APPSTORE_CONNECT_API_KEY`
  - `API_KEY_ID`
  - `ISSUER_ID`
  - `TEAM_ID`

### `cleanup_cache.yml`

- Trigger: when pull request is closed
- Purpose: remove PR-specific GitHub Actions caches

## Notes

- Workflows rely on Fastlane lanes in `fastlane/Fastfile.swift`.
- Keep workflow docs aligned whenever workflow filenames or triggers change.
