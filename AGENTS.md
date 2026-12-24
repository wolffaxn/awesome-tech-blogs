# AGENTS.md

## Project Overview

`awesome-tech-blogs` is a curated Markdown list of technology and engineering blogs maintained by `@wolffaxn`.

- **Content & Stack:** Pure Markdown documentation repository (no application code, build system, or runtime dependencies).
- **Default Branch:** `master` (referenced by the last-commit badge in `README.md`).
- **License:** Creative Commons Attribution-ShareAlike 4.0 International (`LICENSE.txt`).
- **CI/CD & Automation:** GitHub Actions workflows for Markdown linting (`.github/workflows/markdownlint.yml`), link checking (`.github/workflows/links.yml`), and stale issue/PR cleanup (`.github/workflows/stale.yml`), plus weekly Dependabot updates for `github-actions` (`.github/dependabot.yml`).

## Repository Structure

- `README.md` — Main curated list containing badges, intro, `## Company Blogs`, `## Individual Blogs & Channels`, and license notice.
- `LICENSE.txt` — Full CC BY-SA 4.0 International license text.
- `.markdownlint-cli2.jsonc` — Markdown lint configuration (disables `MD013`; sets `MD024` `siblings_only: true` for repeated A–Z letter headings; ignores `.github/` templates).
- `.gitignore` — Ignores common OS and editor files.
- `.github/CODEOWNERS` — Default repository owner (`* @wolffaxn`).
- `.github/dependabot.yml` — Weekly Dependabot updates for `github-actions` with a 7-day cooldown.
- `.github/workflows/markdownlint.yml` — Lints Markdown files via `markdownlint-cli2-action`.
- `.github/workflows/links.yml` — Checks links in `README.md` via `lychee-action` on push/PR and weekly schedule.
- `.github/workflows/stale.yml` — Marks and closes inactive issues/PRs via `actions/stale` (60 days until stale, 7 days until close, `stale` label, `security` exempt).
- `.github/PULL_REQUEST_TEMPLATE.md` — Pull request description template.
- `.github/ISSUE_TEMPLATE/broken_link.md` — Issue template for reporting broken, moved, or outdated blog links.
- `.github/ISSUE_TEMPLATE/suggest_blog.md` — Issue template for suggesting a new blog.

## Verification

GitHub Actions automatically runs Markdown linting (`.github/workflows/markdownlint.yml`) and link checks (`.github/workflows/links.yml`) on pull requests and pushes to `master`. Because no local package manifest or scripts are committed, also verify manually after editing `README.md`:

- Markdown formatting complies with `.markdownlint-cli2.jsonc` and links render cleanly.
- Entries under `## Company Blogs` and `## Individual Blogs & Channels` remain sorted alphabetically and contain no duplicates.
- Review changes with `git diff` before handing off.

## Conventions & Important Details

- **List entry format (`README.md`):** Use `- [Blog Name](https://...)` with HTTPS URLs, no trailing slash on URLs, and no inline descriptions.
- **Alphabetical ordering & A–Z index:** Entries are split into `## Company Blogs` and `## Individual Blogs & Channels`, each with its own `A`–`Z` navigation bar and `### A`–`### Z` letter headings (leaving empty letters unlinked to satisfy Markdown link-fragment lint `MD051`). Keep entries strictly sorted alphabetically within each letter section (case-insensitive, e.g., `N26 Blog` before `Netflix Tech Blog`). For GitHub heading anchor deduplication, a letter heading that appears in both sections uses `#<letter>` in the first section and `#<letter>-1` in the second; when adding or removing a letter heading in `## Company Blogs`, verify whether the corresponding anchor in `## Individual Blogs & Channels` needs updating.
- **GitHub Actions hardening:** Pin all third-party actions to verified 40-character commit SHAs with a trailing `# <tag>` comment, declare minimal `permissions:`, and set `persist-credentials: false` on read-only `actions/checkout` steps.
- **Commit messages:** Older history uses short lowercase imperative messages (e.g., `add more blogs`, `fix broken link`), while recent commits use Conventional Commits (`fix(CODEOWNERS): set default owner`). Prefer concise single-line Conventional Commits unless the user asks otherwise.
- **License integrity:** This is a curated list licensed under CC BY-SA 4.0 (`LICENSE.txt`); do not swap it for a software license unless explicitly requested.

## Agent Guidelines

- Keep edits minimal, focused, and consistent with existing `README.md` formatting.
- Check for existing entries (by organization name and domain) before adding a new blog.
- Do not modify `LICENSE.txt` or files under `.github/` unless explicitly requested.
- Update this `AGENTS.md` whenever repository structure, sections, CI workflows, or verification tooling changes.
