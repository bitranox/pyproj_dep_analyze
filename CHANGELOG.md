# Changelog

All notable changes to this project will be documented in this file following
the [Keep a Changelog](https://keepachangelog.com/) format.


## [Unreleased]

## [4.0.12] - 2026-12-02

### Fixed

- `pyproj-dep-analyze --traceback` and `pyproj-dep-analyze --no-traceback` without a subcommand
  print the help and exit `0`, like a bare `pyproj-dep-analyze`. They used to run an empty
  placeholder that printed nothing. The unused `cli.cli_main` helper is removed;
  `behaviors.noop_main` stays.

## [4.0.11] - 2026-11-18

### Changed

- `lib_layered_config>=8.1.0`: `DeployAction` (and `DeployResult`) are imported from the package
  root instead of the `lib_layered_config.examples` shim, which lib_layered_config 9.0.0 removes.

## [4.0.10] - 2026-11-12

### Fixed

- A failure while shutting down logging no longer replaces the command's result: `main()` used to
  end in a `RuntimeError` traceback ("Queue worker failed to stop within the allotted timeout") when a
  log sink such as an unreachable Graylog stalled lib_log_rich's queue, losing the exit code of a
  finished command. It now prints one warning on stderr and keeps the exit code.
- `notebooks/Quickstart.ipynb` installs the checkout it runs in, so CI's "Execute notebooks" job
  tests the commit under test. It used to install `git+https://github.com/...` every time, which is
  the pushed default branch, so a pull request's notebook run tested the code already there.
  Outside a checkout (a downloaded notebook) it still installs from GitHub.

- The test suite no longer reads the app and host configuration layers of the machine it runs on. An
  autouse fixture points lib_layered_config's three app-root variables (`LIB_LAYERED_CONFIG_ETC`,
  `_MAC_APP_ROOT`, `_PROGRAMDATA`) at an empty directory under `tmp_path`, so a system-wide deploy
  (for example a `/etc/xdg/<slug>/config.d/99-*.toml`) can no longer fail tests locally while CI
  stays green.
- The test suite no longer reads the developer's own user configuration layer. A new autouse fixture,
  `user_layer_in_tmp_path`, points the user layer (`XDG_CONFIG_HOME`, `LIB_LAYERED_CONFIG_MAC_HOME_ROOT`,
  `_APPDATA`, `_LOCALAPPDATA`) at an empty directory under `tmp_path`; `HOME` is left alone, because
  git and uv read it.
- The doctests under `src/` no longer run against the machine's configuration layers: a fixture in
  `tests/conftest.py` never reaches them. The two layer redirects now live in a rootdir `conftest.py`,
  their variable lists in `tests/layer_roots.py`; pyproject sets `testpaths` to include `src` and
  `tests` (which keeps the root `conftest.py` out of doctest collection), adds `tests` to `pythonpath`
  and pyright's `extraPaths`, and gives pyright an execution environment rooted at `tests/`. A test
  checks that every doctest collected from `src/` gets both redirects.
- The git-dependency extraction test compares the extracted `git_url` exactly instead of checking
  that `github.com` appears somewhere in it, so a wrong host such as `xgithub.com` now fails it.
- A private index whose URL merely contains `pypi.org` (for example `https://mypypi.org.internal/simple`
  or `https://pypi.org.mirror.example/simple`) is now queried itself when resolving which index a
  package comes from. The resolver compared the URL as a substring and sent the lookup to public
  pypi.org instead, leaking the private package name and answering from the wrong index. It now
  compares the hostname exactly (`pypi.org`, `www.pypi.org`, any case); `test.pypi.org` is queried on
  its own JSON API rather than on pypi.org's.

### Changed

- Requires `lib_log_rich>=8.2.0`, which backs off from an unreachable Graylog instead of stalling
  the log queue.

## [4.0.9] - 2026-10-15

### Fixed

- The source distribution ships only the package, its tests, its docs, `README.md`, `LICENSE`,
  `CHANGELOG.md` and `pyproject.toml` (an include list). Earlier sdists also carried every other
  root file and, in a local build, anything hidden only through `.git/info/exclude` or a nested
  `.gitignore`. `tests/test_packaging.py` builds the sdist and wheel and checks both; `hatchling`
  joins the dev extra for it.

### Changed

- Ruff selects `C90` (mccabe), so a function over cyclomatic complexity 10, the house hard limit,
  now fails `make test`; before, nothing enforced it.

### Tests

- The `os_windows`, `os_macos`, `os_linux` and `os_posix` markers now skip a test off its platform
  (`pytest_runtest_setup` in `tests/conftest.py`); registered in `pyproject.toml` alone they skipped
  nothing, so a test trusting its marker ran everywhere. `tests/test_platform_markers.py` pins it.

## [4.0.8] - 2026-10-13

### Added
- Python 3.14 and 3.15 are supported versions: declared in the classifiers, so CI and `make test-all` run them.
- `uv.lock` is committed, and `[tool.uv] exclude-newer` sets a cooldown that keeps releases younger
  than it out of the lock. CI installs exactly the locked tree on push and pull request; the nightly
  scheduled run still resolves afresh to catch upstream breakage early.

### Changed
- The install section explains why installing with uv protects against supply-chain attacks and why
  a plain `pip install` from PyPI does not.

## [4.0.7] - 2026-10-12

### Fixed
- **A digit-only `.env` value no longer stops the program.** lib_layered_config 7.1 reads an
  unquoted `.env` or environment value that spells a number losslessly as an int, so
  `ANALYZER__GITHUB_TOKEN=123456` reached `AnalyzerConfigSchema` as a number and was refused with
  `Input should be a valid string`. `AnalyzerConfigSchema` and `AnalyzerSettings` now turn such a
  number back into the text the operator wrote, and the logging setup does the same for
  `LIB_LOG_RICH__SERVICE` and `LIB_LOG_RICH__ENVIRONMENT`. Numeric settings still read as numbers
  and a non-numeric concurrency is still refused.

## [4.0.6] - 2026-10-05
### Fixed
- **`python -m pyproj_dep_analyze` now behaves exactly like the console script.** The module entry
  ran its own `cli_session`, so a usage error (bad flag, unknown command) exited 1 instead of 2.
  It now runs `cli.main()`, the function the console scripts run.

### Changed
- Raised dependency floors across major versions: lib_layered_config 7.0.1 (was 5.6.2); the test suite passes against them. Also raised the remaining dependency and dev tool floors.

## [4.0.5] - 2026-08-01
### Fixed
- **Console output no longer crashes on a legacy codepage.** A Windows console at codepage 1252
  hands Python an `errors="strict"` stream, so writing a non-ASCII character such as a check mark
  raised `UnicodeEncodeError: 'charmap' codec can't encode character` and the command exited
  non-zero *after* its work had already succeeded. Click does not protect against this, and Rich
  raises the same way through its own writer. The new `safe_console` module degrades at the sink:
  a UTF-8 terminal still receives the character, and only a stream that cannot encode it sees
  `[OK]` / `[X]` / `[!]`. Every `click.echo` call site routes through it, and a test fails if a
  module reaches for `click.echo` or builds an unwrapped `Console(file=sys.stdout)` again.


## [4.0.4] - 2026-07-24

### Fixed
- Fixed CI going red under a newer `ruff` release: this repo had no explicit `[tool.ruff.lint].select`, so ruff 0.16's widened default rule set (~920 rules) suddenly applied in full. Pinned the curated bitranox rule selection instead of chasing the default set, then fixed the real violations it surfaced at the root (no rule was added to `ignore` to silence it):
  - `PLR0913`/`PLR0917` (too many/positional arguments): grouped related parameters into small value objects (`_NoteContext`, `_SummaryCounts`, `_EnrichmentMetadata`, `_EnrichedBuildContext` in `analyzer.py`) instead of passing five-plus loose facts around; made click option/argument parameters keyword-only where Click already invokes by keyword.
  - `PLR0911` (too many returns): replaced the `_version_satisfies_constraint` if/elif operator chain with an operator-name-to-comparator mapping.
  - `FBT001`/`FBT002` (boolean positional/default args): keyword-only across `cli.py`, `version_resolver.py`.
  - `PLC0415` (mid-function imports): promoted trivial stdlib/third-party imports to module top (`datetime`, `rtoml`, `GitHubRepoResponseSchema`, `IncludeGroupSchema`, `PyPIUrlMetadata`); kept the CLI-adapter and deferred-import-as-test-idiom cases as documented per-file-ignores.
  - `PLR2004` (magic values): named constants for HTTP status codes (`httpx2.codes.OK`/`NOT_FOUND`), display truncation limits, and the minimum dotted-version-part count.
  - `A002` (builtin shadowing): renamed the `format` parameter to `config_format` on `cli_config`/`display_config`.
  - `SIM102` (nested if): merged into single conditions in `repo_resolver.py` and `tests/conftest.py`.
  - `PERF203`/`PERF401`/`SIM105`: extracted a per-item date parser out of its loop, replaced a manual accumulation loop with `list.extend`, and replaced two `try`/`except`/`pass` blocks with `contextlib.suppress`.
  - `RUF001`/`RUF002`/`RUF003` (ambiguous Unicode): replaced en-dashes and multiplication signs with ASCII in docstrings/comments.
  - `PLW0603` (global statement): documented and kept the one deliberate, guarded module-level logging-runtime cache with a scoped `noqa`.

### Changed
- Added `[tool.ruff.lint].select` (the curated bitranox rule set) plus `[tool.ruff.lint.flake8-type-checking].runtime-evaluated-base-classes = ["pydantic.BaseModel"]` (this project's Pydantic models resolve field annotations at runtime) and two targeted per-file-ignores: `PLR0913` on `cli.py` (Click commands legitimately need many options) and `PERF203` added to the existing `tests/*.py` ignore list (two tests loop over ~100 real-world pyproject.toml fixtures and skip invalid ones per item).

## [4.0.3] - 2026-06-14

### Changed
- Added a `typed_click.py` facade wrapping rich-click's `option` / `version_option` / `argument` decorators behind explicit, fully-known signatures, keeping the CLI strict-clean under pyright (`reportUnknownMemberType`) without disabling the rule (ignore isolated to the facade).
- Bumped internal dependency floors: `lib_cli_exit_tools>=2.3.2`, `lib_log_rich>=6.3.5`, `lib_layered_config>=5.5.2`.

## [4.0.2] - 2026-06-01

### Changed
- Replaced `httpx` with `httpx2` (the Pydantic-maintained successor to httpx) as the async HTTP client for PyPI/GitHub API calls. This is an internal implementation change - the public API of resolver classes and models is unchanged.
- Bumped minimum versions of runtime dependencies (`rich-click`, `lib_cli_exit_tools`, `lib_log_rich`, `lib_layered_config`, `pydantic`).
- Regenerated end-to-end snapshot outputs under `tests/e2e_outputs/` (corrected the embedded project path after the repository move and refreshed live PyPI version data).

### Security
- Documented the previously undocumented `pip-audit` CVE exclusions with their affected package and rationale: `CVE-2026-25990` (Pillow), `CVE-2026-26007` (cryptography), `CVE-2026-4539` (Pygments), `CVE-2026-25645` (requests). All are transitive dev/build-toolchain advisories with no runtime impact.

## [4.0.1] - 2026-02-13

### Changed
- Replaced `scripts/` directory with external `bmk` build tool
- Restructured CI/CD workflows (`default_cicd_public.yml`, `default_release_public.yml`)
- Added `extract-metadata` composite GitHub Action
- Rewrote Makefile to use `bmk` for all build tasks
- Updated import-linter architecture contracts to properly layer `python_version_parser`
- Updated 10 dependencies to latest versions

### Fixed
- Fixed litestar test data TOML parsing error (duplicate `lint` key under `tool.ruff`)
- Fixed `FakeConfig` test compatibility with `lib_layered_config` `redact` parameter
- Fixed shell script formatting and shellcheck warnings in `reset_git_history.sh`

### Removed
- Removed `scripts/` directory (replaced by `bmk` tool)
- Removed `tests/test_scripts.py`

## [4.0.0] - 2025-12-13

### Breaking Changes
- **`direct_dependencies`** now only includes runtime dependencies (previously included all dependencies including optional extras)

### Added
- **`optional_dependencies`** field in `EnrichedEntry` - dict mapping extra name to list of package names
  - Groups optional dependencies by their extra (e.g., `"dev"`, `"test"`, `"docs"`)
  - Example: `{"dev": ["pytest", "ruff"], "docs": ["sphinx", "myst_parser"]}`
- `_extract_optional_dependency_names()` function to extract and group optional dependencies
- `_extract_extra_name()` helper function to parse extra names from requirement markers

### Changed
- `_extract_dependency_names()` now filters out dependencies with `extra ==` markers by default
- Added `include_optional` parameter to `_extract_dependency_names()` for backwards compatibility

## [3.1.0] - 2025-12-13

### Changed
- **Python 3.10+ compatibility** - lowered minimum Python version from 3.13 to 3.10
- Switched from `tomllib`/`tomli` to `rtoml` (Rust-based TOML parser) for consistent cross-version support
- Updated CI matrix to test Python 3.10, 3.11, 3.12, and 3.13
- Updated Ruff target version from `py313` to `py310`

### Added
- **"Why pyproj_dep_analyze?"** section in README explaining security motivation for dependency analysis in AI-assisted "vibe coded" applications
- Documented common supply chain attack vectors: typosquatting, dependency confusion, malicious updates, abandoned package takeover, protestware, hidden malware
- Added `rtoml>=0.11.0` as runtime dependency (replaces conditional `tomli` backport)
- Python version classifiers for 3.10, 3.11, 3.12, 3.13 in package metadata

### Removed
- Removed conditional `tomli` dependency (no longer needed with `rtoml`)

## [3.0.0] - 2025-12-07

### Added
- **Version metrics** (`VersionMetrics` model) - computed release pattern metrics for quality assessment:
  - `release_count`, `latest_release_age_days`, `first_release_age_days`
  - `avg_days_between_releases`, `min_days_between_releases`, `max_days_between_releases`
  - `releases_last_year`, `release_dates`
- **Download statistics** (`DownloadStats` model) - popularity metrics from pypistats.org:
  - `total_downloads`, `last_month_downloads`, `last_week_downloads`, `last_day_downloads`
- **Stats resolver** (`StatsResolver` class) - async fetcher for pypistats.org API with caching
- New fields in `PyPIMetadata`: `version_metrics`, `download_stats`
- Exported new models: `VersionMetrics`, `DownloadStats`, `StatsResolver`

### Changed
- Restructured README with comprehensive CLI reference, Python API documentation, and data model tables
- Added clear project scope boundaries documenting `pyproj_dep_scan` and `pyproj_dep_update` as separate projects

### Performance
- Added `@lru_cache` to `parse_requires_python` (maxsize=256) - ~100x faster on repeated calls
- Added `@lru_cache` to `_extract_version_from_tag` (maxsize=512)
- Added `@lru_cache` to `_parse_github_url` (maxsize=256)

### Tests
- 640 tests (up from 505)

## [2.0.0] - 2025-12-04

### Added
- **Enriched analysis mode** with `run_enriched_analysis()` and `write_enriched_json()` for comprehensive metadata
- **Package index detection** (`IndexResolver`) - detects configured indexes from pip config, environment, pyproject.toml
- **Repository metadata resolution** (`RepoResolver`) - fetches GitHub/GitLab repository information
- **PyPI metadata enrichment** - extracts author, license, release dates, requires_dist from PyPI API
- New domain models: `EnrichedAnalysisResult`, `EnrichedEntry`, `EnrichedSummary`, `PyPIMetadata`, `RepoMetadata`, `IndexInfo`
- New enums: `IndexType`, `RepoType`, `CompatibilityStatus`, `VersionStatus`, `ConfigFormat`, `DeploymentTarget`
- CLI command `analyze --enriched` for enriched JSON output with full metadata
- Support for uv tool configuration (`[tool.uv]` index sources)
- Python compatibility tracking per dependency across all target Python versions
- Dependency graph extraction from `requires_dist` metadata
- 505 tests (up from 384)

### Changed
- Unified data architecture using Pydantic models throughout (eliminated dataclass-to-Pydantic conversions)
- `OutdatedEntry`, `AnalysisResult` converted from dataclasses to Pydantic models for consistent serialization
- `VersionResult` now includes optional `pypi_metadata` field for enrichment
- Extended `PyprojectSchema` to support PDM, Hatch, and dependency-groups (PEP 735)
- Improved dependency extraction with better marker parsing and git URL handling
- `config show` command now supports `--format json` option

### Fixed
- Proper enum serialization in JSON output using `model_dump(mode="json")`

## [1.1.0] - 2025-12-03

### Changed
- Simplified logging initialization by using `lib_log_rich` default settings for `attach_std_logging()`

## [1.0.0] - 2025-12-02

### Added
- Core dependency analysis functionality for pyproject.toml files
- `Analyzer` class with async support and configurable concurrency
- PyPI and GitHub version resolution with caching
- Python version compatibility checking via `requires-python` parsing
- CLI commands: `analyze`, `config`, `config-deploy`, `info`, `hello`, `fail`
- Layered configuration system (defaults → app → host → user → env)
- JSON output format for analysis results
- Comprehensive test suite with 384 tests
