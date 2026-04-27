# Changelog

All notable changes to Encre are documented here.

This file follows the [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
format. Versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

**Note:** Entries for versions 1.0.0 and earlier have been reconstructed from
git history. The project did not maintain a changelog prior to version 1.1.0.
Dates are derived from commit timestamps; descriptions are inferred from
commit messages and file diffs.

---

## [Unreleased]

---

## [1.1.0] - 2026-04-24

### Added

- `CITATION.cff` with `preferred-citation` block, `doi` field, and
  `identifiers` entry, enabling GitHub's Cite this repository to render
  correctly.
- `CITATION.md` at repo root with BibTeX, APA, and plain text citation
  formats.
- `.zenodo.json` `version` field and `related_identifiers` entry linking
  Encre to the renoir Zenodo record (DOI 10.5281/zenodo.19675349) with
  relation `isSupplementTo`.
- ORCID badge and How to cite section in `README.md`.
- `CODE_OF_CONDUCT.md` (Contributor Covenant 2.1).
- `CONTRIBUTING.md` covering issue reporting, lesson change proposals,
  coding conventions, local setup, dual-track parity, and commit style.
- `CHANGELOG.md` (this file).
- `.github/ISSUE_TEMPLATE/bug_report.yml` and
  `.github/ISSUE_TEMPLATE/lesson_feedback.yml`.
- `.github/PULL_REQUEST_TEMPLATE.md`.
- `SECURITY.md` with disclosure policy.
- `AUTHORS.md` listing contributor affiliations and ORCID.

### Changed

- `CITATION.cff` version updated to `1.1.0`; release date to ISO format
  `2026-04-24`.
- `README.md` title updated to include py5 alongside Processing.py.

---

## [1.0.0] - 2026-01-06

*Reconstructed from git history. See note at top of file.*

### Added

- Initial release of the complete 17-lesson creative coding curriculum.
- Lessons 01 through 17, each with a `.pyde` (Processing Python Mode) and
  a `_py5.py` (standalone py5) version.
- Six-day advanced workshop covering face detection, video processing,
  machine-learning art, text and gesture recognition, installation art, and
  physics simulation.
- `utils/palette_exporter.py` and `utils/data_bridge.py` for renoir
  integration.
- `docs/processing_cheatsheet.md`, `docs/renoir_integration.md`, and
  `docs/curriculum_details.md`.
- `assets/` directory structure for palettes and images.
- `lessons/09_palette_driven/data/monet.json` sample palette.
- `.zenodo.json` and initial `CITATION.cff` for Zenodo DOI
  10.5281/zenodo.18160393.
- Zenodo DOI badge in `README.md`.
- MIT licence.

---

[Unreleased]: https://github.com/MichailSemoglou/encre/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/MichailSemoglou/encre/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/MichailSemoglou/encre/releases/tag/v1.0.0
