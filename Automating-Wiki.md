## Automating Wiki

This repository publishes `.github/wiki` content to the GitHub Wiki via workflow:

- `.github/workflows/publish_docs_to_wiki.yml`

## Setup steps

1. Enable GitHub Wiki in the repository.
2. Create a Personal Access Token for a bot/service account with repository write access.
3. Save the token as repository secret `NIMBLE_DEV_TOKEN`.
4. Push changes to `.github/wiki/**` on `main` (or `master`) to trigger publishing.

## Notes

- The workflow delegates to `nimblehq/github-actions-workflows/.github/workflows/publish_wiki.yml`.
- Keep page names and `_Sidebar.md` links consistent to avoid broken wiki navigation.
