# Contributing to pdfskiff

Use English for code, comments, documentation, commit messages and pull requests.

## Branches

- Start each task from the latest `develop`. Use a focused branch such as
  `feature/batch-conversion`, `fix/output-collision` or `docs/setup`.
- Open a pull request into `develop` with a summary and verification steps.
  Keep unrelated changes in separate pull requests.
- Reserve `main` for releases. Open a release pull request from `develop` to
  `main` after testing the release candidate. Tag the merged release on `main`.
- Never push commits directly to `develop` or `main`.

Use synthetic documents for tests. Keep personal files, generated PDFs and
local LibreOffice profiles out of the repository.
