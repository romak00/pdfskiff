# First release plan

A local CLI for converting one or more Writer documents to PDF. Start with
DOC, DOCX, ODT and RTF on Linux. Keep inputs in place and preserve existing
PDFs by default.

## Design

Use Go and its standard library for the executable. Go provides argument
parsing, subprocess control, timeouts, file operations and a test runner.
Use a separately installed LibreOffice Writer for import, layout and PDF
export. This keeps the Go build small and lets users update the renderer
through their package manager. Rendering depends on the installed fonts
and LibreOffice version.

Keep the command in the module root and conversion logic in
`internal/convert`. The command owns flags, batch reporting and exit codes.
The converter owns file checks, LibreOffice execution and publication of
each PDF. Use sequential jobs to bound resource use and keep diagnostics in
input order.

## Implementation order

1. **Conversion** — Locate LibreOffice, validate inputs and run each export
   with a fresh profile and a deadline. Stage output on the destination
   filesystem. Check the PDF before publishing it and clean up on failure.
2. **CLI** — Accept multiple paths, an optional output directory, an explicit
   overwrite flag and a per-file timeout. Reject ambiguous output names.
   Continue after individual failures and report a nonzero exit status.
3. **Verification** — Test paths, collisions, timeouts, failed exports and
   cleanup. Generate fixtures for all four formats and verify PDF text with
   Poppler. Run checks in GitHub Actions on pull requests.
4. **Usage** — Document installation, examples, exit codes, font limitations
   and the local test workflow. Check the instructions on a clean build.

## Release check

Convert all four formats in one invocation. Verify readable text, unchanged
sources and predictable behavior on a second run. Review failure messages
for a missing executable, unsupported input and an existing destination.
Keep GUI, watch mode and additional office formats for future work.
