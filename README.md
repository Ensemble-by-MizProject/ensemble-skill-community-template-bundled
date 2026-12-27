# Ensemble Community Skill Template (Bundled Pack)

Starter repository template for publishing a multi-skill pack of community `SKILL.md` files for Ensemble, verified and sealed with `Ensemble-by-MizProject/ensemble-skillchecks-ci`.

Only publishing one skill? Use `Ensemble-by-MizProject/ensemble-skill-community-template` instead. Publishing a deep fandom mechanics or worldbuilding reference? Use `Ensemble-by-MizProject/ensemble-skill-community-descriptive-template`.

## Single-Skill vs. Bundled Pack

| Aspect | Single-Skill Template | Bundled Pack Template (This Repo) |
|---|---|---|
| Repository | `Ensemble-by-MizProject/ensemble-skill-community-template` | `Ensemble-by-MizProject/ensemble-skill-community-template-bundled` |
| Best For | One standalone skill with its own release rhythm | Related writing craft skills grouped in one pack |
| User Install Experience | Installs one skill directly | Users can review every skill and cherry-pick only the ones they want |
| CI & Packaging | `community-root` layout, sealed tag + `bundle-manifest.json` | `community-root` layout, sealed tag + `bundle-manifest.json` covering all skills |

## Repository Layout

Each skill in the pack sits in its own top-level folder containing a single `SKILL.md`:

```text
.
├── .github/
│   └── workflows/
│       └── skills-ci.yml
├── chapter-cliffhanger-audit/
│   └── SKILL.md
├── slow-burn-pacing/
│   └── SKILL.md
├── workskin-accessibility-check/
│   └── SKILL.md
├── .gitignore
├── LICENSE
└── README.md
```

## Quick Start

1. Select **Use this template** on GitHub to create a new public repository under your account.
2. Replace, remove, or add top-level `<skill-slug>/SKILL.md` folders as needed (up to `100` skills per repository).
3. Inside each `SKILL.md`, update the YAML frontmatter:
   - `name`: lowercase slug matching the folder name.
   - `author`: your GitHub handle (remote GitHub installs always normalize `<author>` to your lowercased repository owner).
   - `version`: strict SemVer (`MAJOR.MINOR.PATCH`, starting at `1.0.0`).
   - `category` and `subcategory`: canonical taxonomy tags (for example, `craft` / `pacing-and-structure`, `publishing` / `html-and-accessibility`, `canon` / `fandom-mechanics`, or `lore` / `descriptive-world`).
   - `description`, `tags`, and `fandom`: clear discovery metadata for the review modal and marketplace.
4. Update the copyright holder in `LICENSE` if keeping the MIT license.
5. Push to `main`. GitHub Actions runs `Ensemble-by-MizProject/ensemble-skillchecks-ci@v1`, indexes every skill, seals an immutable release tag, and publishes a GitHub Release with `bundle-manifest.json`.

## Cherry-Picking Individual Skills in Ensemble

Users never have to install an entire pack to use one skill:

- **Pack review modal:** Pasting `https://github.com/<owner>/<repo>` into Ensemble downloads the sealed archive in memory, audits each `<slug>/SKILL.md` independently, and lets the user check only the skills they want to install. Any blocked skill stays visible with its finding codes and cannot be installed.
- **Single-skill fast path:** Users and marketplace links can target one skill directly via `<owner>/<repo>#<skill-slug>` (or `<owner>/<repo>@<commitSha>#<skill-slug>`). Ensemble fetches only that single `SKILL.md` and verifies its SHA-256 digest against the sealed `bundle-manifest.json`.
- **Offline archive import:** Users can download `ensemble-skills-<version-id>.tar.gz` or `.zip` from the GitHub Release (or a standalone `.md` with required `name`, `author`, `version`, and `description` frontmatter) and import/cherry-pick directly inside Ensemble Desktop.
- **Per-skill updates:** Updating checks only the skills a user actually installed from your pack.

## Slug, Namespace & SemVer Rules

- **Slugs & namespaces:** `2` to `64` characters, lowercase ASCII letters (`a-z`), digits (`0-9`), hyphens (`-`), or underscores (`_`), starting with a letter or digit.
- **Reserved author namespaces:** Remote repositories cannot use `community`, `local`, `ensemble`, `bundled`, `system`, or `official` as `<owner>`.
- **Strict SemVer (`version`):** Bump each edited skill's `version` (`MAJOR.MINOR.PATCH`) independently whenever its `SKILL.md` changes. If a file's SHA-256 digest changes without a version bump, Ensemble flags an explicit warning before allowing updates.
- **Pack limits:** Maximum `100` skills per repository, `<= 256 KB` per `SKILL.md`, `<= 5 MB` compressed archive, and `<= 10 MB` uncompressed read limit.

## Security Checks Enforced by CI

Every skill folder in the pack must pass `Ensemble-by-MizProject/ensemble-skillchecks-ci@v1`:

- Strictly `.md`, valid UTF-8, non-empty, `<= 256 KB`, zero embedded NUL bytes, no symlinks, and no `..` traversal paths.
- Zero Unicode tag chars, variation selector smuggling, bidi Trojan Source controls, invisible zero-width chars, or raw emojis.
- Only internal `ensemble://project/*`, `ensemble://guide/*`, and `ensemble://skills/community/<author>/<slug>` URIs plus curated HTTPS canon/fandom reference domains (`*.fandom.com`, `*.wiki.gg`, `*.miraheze.org`, `en.wikipedia.org`, `wiki.hoyolab.com`, `www.sekaipedia.org`, `www.reddit.com`, `forums.spacebattles.com`, `www.youtube.com`, `youtu.be`) are permitted. Non-allowlisted URLs, `http://`, `www.`, `ftp://`, `file://`, `javascript:`, `data:`, and HTML links/images are blocked.
- Zero fenced executable or shell code blocks, shebangs, shell prompts, CLI commands, or tool flags.
- Zero prompt-override or approval-bypass directives.

To corroborate the built-in scan with Semgrep or Gitleaks, uncomment `third-party-reports` and `required-scanners` in `.github/workflows/skills-ci.yml`.

## Sealed Release Tags & `bundle-manifest.json`

On every passing `push` to `main` (or `workflow_dispatch`), `.github/workflows/skills-ci.yml`:

1. Computes a deterministic tag: `v<base-version>-<YYYYMMDD>.<12-lowercase-hex>`.
2. Seals an annotated Git tag pointing to the exact scanned commit SHA.
3. Publishes a GitHub Release with:
   - `bundle-manifest.json` (contains `verdict`, `versionId`, `commitSha`, `contentSha256`, and every skill's SHA-256 digest)
   - `skills-index.json`
   - `verdict-summary.md`
   - `ensemble-skills-<version-id>.sha256`
   - `ensemble-skills-<version-id>.tar.gz`
   - `ensemble-skills-<version-id>.zip`

Update `base-version` in `.github/workflows/skills-ci.yml` when starting a new pack release series.

## Optional: Sharing `.er` Plugins

Skills are pure Markdown guidance files and may be distributed individually or bundled in packs. By contrast, executable `.er` plugins must be released via GitHub Releases and verified with behavioral runtime CI via `Ensemble-by-MizProject/ensemble-plugin-scan-ci`. Use `Ensemble-by-MizProject/ensemble-plugin-template-sample` as a plugin starting point.
