# frog-umbrella/.github

Org-default community health files for the frog-umbrella organization.

## What lives here

- `.github/PULL_REQUEST_TEMPLATE.md` -- default PR body for any frog-umbrella repo without its own override.
- `.github/ISSUE_TEMPLATE/default.md` -- default issue body, same pattern.

GitHub honors files in this special-named repo as org-wide defaults. Any frog-umbrella repo without a per-repo `.github/PULL_REQUEST_TEMPLATE.md` or `.github/ISSUE_TEMPLATE/` falls back to these.

## Dual surface

These templates serve two audiences:

1. **Human-UI auto-seed.** When a developer clicks "New PR" or "New issue" in a private consumer repo, GitHub seeds the body with the template here.
2. **Claude's loaded context.** `dev-platform/CLAUDE-org.md` `@-imports` these files so the structure CLI-driven PRs follow matches the structure humans see.

Single source of truth: this repo. Drift is impossible by construction.

## Editing

If you change the structure (sections, ordering, comments), the change applies to both audiences automatically. No follow-up edit in `dev-platform/CLAUDE-org.md` is needed unless you're changing the surrounding rules (which sections are required, when fields apply, etc.). For convention changes, edit `dev-platform/CLAUDE-org.md` and `dev-platform/docs/issue-tracking.md` as well.
