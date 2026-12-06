# Epigenica Fork — Rebranding Change Log

This document summarises all Epigenica-specific changes made to the
`dds_web` and `dds_cli` forks. All changes follow a **conflict-avoidance
strategy**: new files are added rather than editing upstream files where
possible; upstream files are only touched with minimal, surgical changes.

---

## dds_web

### CI / GitHub Actions (`.github/workflows/`)

| File                         | Change                                                                                                                                                                                                                                                                |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `publish_and_trivyscan.yml`  | Build troubleshooting PDF from `docs/troubleshooting_epigenica.md` instead of `docs/troubleshooting.md`; extract version from `dds_web/version.py` and use it as the Docker image tag on `dev` pushes and as the `DDS_VERSION` build arg (replaces `github.ref_name`) |
| `linkspector.yml`            | Kept at upstream state (disabled in GitHub Actions UI)                                                                                                                                                                                                                |
| `trivy-scheduled-master.yml` | Kept at upstream state (disabled — Epigenica has no `master` branch)                                                                                                                                                                                                  |

### Templates (`dds_web/templates_brand/`)

New Epigenica-specific template overrides loaded ahead of `templates/` via
Flask's `ChoiceLoader`.

| File                        | Change                                                                                                                                                                                           |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `components/navbar.html`    | Epigenica logo; "Download DDS" → `epigenica.github.io/dds_cli/installation_epigenica/`; "Documentation" → `epigenica.github.io/dds_cli/`; added Troubleshooting and Technical Overview nav links |
| `base.html`                 | Footer: removed User Agreement link; kept only Privacy Policy link; favicon → `img/epigenica_favicon.png`                                                                                        |
| `troubleshooting.html`      | CLI docs link → `epigenica.github.io/dds_cli/`; version check link → GitHub Releases; contact email → `data.team@epigenica.se`                                                                   |
| `user/register.html`        | Removed User Agreement link and checkbox reference                                                                                                                                               |
| `user/userexists.html`      | Installation link → `epigenica.github.io/dds_cli/installation_epigenica/`; docs link → `epigenica.github.io/dds_cli/`                                                                            |
| `mail/project_release.html` | CLI docs link → `epigenica.github.io/dds_cli/`                                                                                                                                                   |
| `mail/project_release.txt`  | CLI docs link → `epigenica.github.io/dds_cli/`                                                                                                                                                   |
| `mail/mail_base.html`       | Contact email → `data.team@epigenica.se`                                                                                                                                                         |
| `404.html`                  | Contact email → `data.team@epigenica.se`                                                                                                                                                         |
| `privacy_policy.html`       | Organisation name → Epigenica; contact email → `data.team@epigenica.se`                                                                                                                          |

### Static assets (`dds_web/static/img/`)

| File                    | Type         | Change                                                                                                                               |
| ----------------------- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| `epigenica_favicon.png` | **New file** | 256×256 transparent favicon made from the Epigenica dots mark (`epigenica_logo_light_bg.png`); upstream `favicon.png` left untouched |

### Forms (`dds_web/forms.py`)

| Change                                                                                                                  |
| ----------------------------------------------------------------------------------------------------------------------- |
| `policy_checkbox` label: "I have read and agree to the Privacy Policy linked above." (removed User Agreement reference) |

### Troubleshooting PDF source (`docs/troubleshooting_epigenica.md`)

New file replacing `docs/troubleshooting.md` as the pandoc source for
`dds_web/static/dds-troubleshooting.pdf`. Upstream file left untouched.

Key substitutions:

- `delivery@scilifelab.se` / `nima.rafati@epigenica.se` → `data.team@epigenica.se`
- `delivery.scilifelab.se` → `dds.epigenica.se`
- "SciLifeLab Data Centre" → "Epigenica support"
- CLI docs links → `epigenica.github.io/dds_cli/`
- Installation links → `epigenica.github.io/dds_cli/installation_epigenica/`
- PyPI installation option removed (executable-only)
- User manual PDF link replaced with GitHub Pages docs URL
- ASCII art banner CJK bracket characters replaced with ASCII `(` `)` (LaTeX compatibility)
- ASCII art banner URL → `https://dds.epigenica.se/`

---

## dds_cli

### Sphinx configuration (`docs/conf.py`) — surgical upstream edit

| Change                                                                                                 |
| ------------------------------------------------------------------------------------------------------ |
| `author` → `"Epigenica"`                                                                               |
| `github_user` → `"epigenica"`, `github_repo` → `"dds_cli"`                                             |
| `copyright` → dynamic: `f"2021-2022, SciLifeLab Data Centre; {datetime.date.today().year}, Epigenica"` |
| `exclude_patterns` → added `"installation.rst"` to suppress upstream file                              |
| Added `rst_prolog` with substitutions: `\|org\|`, `\|dds_url\|`, `\|contact_email\|`                   |
| `\|contact_email\|` → `data.team@epigenica.se`                                                         |

### Installation page

| File                              | Type         | Change                                                                                                                                                                            |
| --------------------------------- | ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `docs/installation.rst`           | Upstream     | Restored byte-for-byte; excluded from build via `conf.py`                                                                                                                         |
| `docs/installation_epigenica.rst` | **New file** | Epigenica-specific install page served at `/installation_epigenica/`; links to `github.com/Epigenica/dds_cli/releases`; lists all binary filenames from `build-binaries-fork.yml` |

### Index (`docs/index.rst`) — surgical upstream edit

- Uses `\|org\|`, `\|dds_url\|`, `\|contact_email\|` substitutions throughout
- Account-getting section rewritten for Epigenica (removed SciLifeLab/`delivery@scilifelab.se` references)
- Removed Uppmax/Dardel from HPC list
- toctree: `installation` → `installation_epigenica`
- Technical overview URL → `https://dds.epigenica.se/technical`

### GitHub Actions

| File                        | Type            | Change                                                                                                                                                                                              |
| --------------------------- | --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `docs-github-pages-cli.yml` | Upstream        | Left untouched; kept disabled                                                                                                                                                                       |
| `epigenica-docs-pages.yml`  | **New file**    | Builds and deploys CLI docs to GitHub Pages; uses only `actions/*` (org-policy compliant); deploys via plain `git push` to `gh-pages`; triggers on push to `master`, `dev`, and `workflow_dispatch` |
| `build-binaries-fork.yml`   | Epigenica-owned | Added `macos-latest` ARM64 build target; added `release` trigger; `RELEASE_TAG` handles `workflow_dispatch`, `release`, and `push` events                                                           |

---

## Contact email

`data.team@epigenica.se` — used everywhere in place of the upstream
`delivery@scilifelab.se`.
