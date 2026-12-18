# Verification

How to verify changes to this repository. This is a docs-only GitHub
profile repo: there is no hosted deployment and nothing to smoke-test.

## Where this runs

There is **no hosted deployment**. This repo holds the README that GitHub
renders as the profile page for user `03c` (github.com/03c); GitHub renders
it directly from the default branch (`master`). There is no separate live
or staging URL to discover — the rendered profile page on github.com *is*
the surface.

## Propagation

There is no CI or deploy pipeline. A merge to `master` is reflected on the
profile page as soon as GitHub re-renders it; there is no build artifact or
SHA-based propagation to poll. Verifying a merge means confirming the
merged content appears on the rendered profile page.

## Checks that apply

The repo has **no lint, build, or test tooling** — do not invent checks
that don't exist. The only checks that apply:

1. **Markdown sanity** — headings, tables, and lists render correctly;
   no broken structure.
2. **External links** — links in the README resolve (no dead links).

## Smoke tests

Not applicable. Nothing is deployed, so there is nothing to smoke-test and
no write/staging concerns.

## Auth

None beyond normal repo push access. No credentials or secrets are needed
to verify this repo, and none may be committed.