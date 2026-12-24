# Changelog

All notable changes to `scitex-dict` are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Fixed

- `DotDict.update()` with another `DotDict` stored wrong entries or failed: it read the
  keys as pairs, so `{"ab": 5}` became `{"a": "b"}`.
- `flatten()` raises `ValueError` when two values would get the same key. It kept only
  the last one before.

### Changed

- CI: the checks (tests, import, audit, docs) run on GitHub's own machines when the organization
  variable `CI_CHECKS_RUNS_ON` says so. Releases stay on our runners.
- A pushed `v*` tag whose commit is on `main` and whose version matches
  `pyproject.toml` now runs the tests, builds, publishes to PyPI (trusted
  publishing) and creates the GitHub release, with no manual dispatch.
  `workflow_dispatch` stays optional: from `main` with `publish=true` it
  re-runs publication of an existing tag; with `publish=false` it qualifies a
  branch without publishing.

## [0.1.8] — 2026-06-20

- CI: reconcile workflow set to the canonical scitex-app-compliant suite
  (import-smoke, tests matrix, docs, quality audit, release, newb); drop
  the non-compliant ``ci.yml`` / ``release.yml`` that drifted in.
- CI(tests): isolate the Codecov uploader per matrix leg via a per-job
  ``HOME`` under ``runner.temp`` and set ``disable_safe_directory: true``.
- Chore: back-merge ``main`` into ``develop`` (release-meta + PS-168
  audit exception) ahead of the patch release.

## [0.1.7] — 2026-05-09

- Fix CI: repair docs + quality workflows after upstream template changes.
- Tests: rewrite for PA-307 test-quality (TQ002/TQ003/TQ007).
- CI(codecov): disable PR comments (``comment: false``) to stop email noise.

## [0.1.6] — 2026-05-07

- Fix workflows: standardize to scitex-dev canonical set.
- Resync integrated release pipeline from scitex-dev v0.11.20.

## [0.1.5] — 2026-05-01

- **Deps**: adopt three-tier pyproject.toml policy; add ``scitex-dev>=0.11.7``
  as hard dependency for Skills / Docs entry-point registration.
- **Docs**: add CHANGELOG.md, Architecture + Demo sections, skill pages
  (installation/quick-start/python-api), canonical README structure per
  ecosystem audit (PS120/PS127/PS131/PS133/PS141/PS142/PS143).
- **CI**: add docs.yml, quality workflow, release pipeline, publish-pypi.yml,
  weekly doc-quality workflow.
- **Audit**: integrate audit-all into the test suite.

## [0.1.4] — 2026-04-30

- Add canonical ``__version__`` block via ``importlib.metadata``.
- PA501 + PA201 compliance: ``from __future__ import annotations``,
  ``__version__`` in ``__all__``.
- Add canonical skill frontmatter (name, description, tags) to all skill
  pages.
- Release-safety: opt-in publish-pypi.yml (``workflow_dispatch`` only).
- Audit-project compliance: tests mirror source layout.

## [0.1.3]

- Initial CHANGELOG entry — see git log for prior history.
