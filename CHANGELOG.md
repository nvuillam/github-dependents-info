# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Beta

- The Docker image is now published only on GitHub Container Registry, and the GitHub Action uses it from there. If you run the image yourself, replace `nvuillam/github-dependents-info` with `ghcr.io/nvuillam/github-dependents-info`: the versions already on Docker Hub stay available, but its `latest` tag is no longer updated
- AI usage summary with `ANTHROPIC_API_KEY`: use `claude-haiku-5-5` by default, as `claude-3-5-haiku-latest` is retired and its requests fail. The `temperature` is no longer sent, as recent models refuse it
- AI usage summary: replace the other default models that are retired: `gpt-6-luna` with `OPENAI_API_KEY`, `command-r-08-2024` with `COHERE_API_KEY`, `groq/openai/gpt-oss-20b` with `GROQ_API_KEY`

## [4.2.0] 2026-12-04

- Fix AI usage summary never generated since v3.1.0 (`No module named 'litellm'`): `litellm` had been dropped from the dependencies
  - New `llm` extra: `pip install "github-dependents-info[llm]"`
  - The Docker image (used by the GitHub Action) installs the `llm` extra, from the released sources instead of the latest PyPI version
  - When `litellm` is not installed, the warning explains how to install it, and a warning annotation is displayed on the GitHub Actions run summary when the summary can not be generated
- Security: upgrade `soupsieve` to 4.1.4 (CVE-2026-126190, CVE-2026-126191, CVE-2026-126193) and `authlib` (dev) to 1.9.11
  - Python `>=3.11.5` is now required (was `>=3.11`), as fixed `soupsieve` versions do not support Python 3.11.0 to 3.11.4
- Upgrade dependencies

## [4.1.0] 2026-10-31

- GitHub Action: add `no-pagination` input as an alias of `pagination: "false"`, and document all action inputs in README ([#1259](https://github.com/nvuillam/github-dependents-info/issues/1259))
- Replace local MegaLinter skills and sub-agents with the official MegaLinter Claude Code plugin (`megalinter@megalinter`), declared in `.claude/settings.json`
- Fix broken README rendering (options table and lists): marker tags mentioned in the documentation are now HTML-escaped so the badge update no longer injects badges inside them

## [4.0.0] 2026-08-31

- **BREAKING CHANGE**: Python `>=3.11` is now required (dropped support for Python 3.10), as `pandas` 3 does not support Python 3.10 anymore
- Upgrade `pandas` to v3
- Add MegaLinter skills and sub-agents, pin MegaLinter flavor and version
- Fix MegaLinter findings: ruff cleanup (module logger, simplified option access, narrowed exception handlers), align ruff isort layout with the isort configuration
- Replace `coverage-badge` with `anybadge` to generate the coverage badge (`coverage-badge` imports `pkg_resources`, removed in setuptools 82)
- Upgrade dependencies: `soupsieve`, `cryptography`, `nltk` and `setuptools` security floors
- Never lose a previously generated AI summary: when a new summary can not be generated (no API key anymore, no credit left, rate limit, timeout...), reuse the summary found in the CSV cache or in the existing markdown file, instead of removing it from the output
  - The AI summary is now surrounded by `<!-- gh-dependents-info-summary-start -->` and `<!-- gh-dependents-info-summary-end -->` markers so it can be found again by later runs

## [3.2.1] 2026-06-14

- Upgrade dependencies

## [3.2.0] 2026-05-15

- Use OIDC for secure tokenless publishing in GitHub Actions
- Upgrade dependencies

## [3.1.0] 2026-04-20

- Upgrade dependencies

## [3.0.0] 2025-12-25

- Generate AI-powered summary of dependent repositories using LiteLLM
  - New options:
    - `--llm-summary / --no-llm-summary`: Enable or disable the AI-generated summary (default: enabled)
    - `--llm-model`: Specify the LiteLLM model to use (default: environment variable or default model)
    - `--llm-max-repos`: Cap the number of repositories sent to the summary prompt (default: 500)
    - `--llm-max-words`: Cap the length of the generated summary (default: 300)
    - `--llm-timeout`: Set timeout (in seconds) for the LLM call (default: 120)

## [2.0.2] 2025-12-14

- Fix retry mechanism to handle large results

## [2.0.1] 2025-12-14

- Fix Github Action

## [2.0.0] 2025-12-14

### Features

- Add capability to filter by owner (`--owner`) and document usage (#744)
- Add pagination controls for large repositories (`--max-scraped-pages`, `--pagination/--no-pagination`, `--page-size`) plus multi-file markdown exports with tests (#748, #5877b0e)
- Replace synchronous `requests` calls with async `httpx` and parallel scraping for faster data collection (#750)
- Update GitHub Action to expose all options (owner, pagination, CSV, verbosity, etc.) and refresh default inputs (#745, #746)

### Fixes

- Fix total dependents count (#607)
- Refactor update logic in `sources_all_df` to ensure proper data type handling and keep resumed crawls consistent (#749)

### Dependencies

- Upgrade project
- Upgrade dependencies (pandas 2.3, rich 14, httpx 0.28, black 25, pylint 4, pytest 9, etc.) and align packaging with Python 3.10+

### CI

- Upgrade MegaLinter, pytest, and related tooling; refactor CLI tests to share fixtures and run faster (#743)
- Test on Python 3.10, 3.11, 3.12, 3.13, 3.14 and gate safety scans on secret availability (#747, #742)
- Refresh workflow actions (setup-python 6.1.0, create-pull-request v8, cache/upload-artifact v6)
- Update release workflow to reuse pinned Python/Poetry versions and publish with refreshed Docker tags (#746)
- Add release-version in Makefile

## [1.6.3] 2023-03-03

- Set outputrepo as not required in the GitHub Action definition
- Test case: check update of README file with _Used by_ badge

## [1.6.2] 2023-02-26

- Fix issue with hyperlink when outputrepo is not set

## [1.6.0] 2023-02-20

- New config `outputrepo` allowing to run stats on another repository
- Setup Github Dependents Info on own repo
- Update doc to explain how to authorize GitHub Actions to create Pull Requests

## [1.5.1] 2023-12-31

- Fix repository display & release job

## [1.5.0] 2023-12-29

- Enhance display of repositories in markdown

## [1.4.0] 2023-12-20

- Allow to override hyperlink on README badge using option **--docurl**
- Also fetch GitHub repositories avatars, for a nicer result in markdown :)

## [1.3.2] 2023-12-18

- Fix markdown table

## [1.3.1] 2023-12-18

- Fix GitHub Action

## [1.3.0] 2023-12-18

- Build & upload Docker image nvuillam/github-dependents-info on docker hub & ghcr.io
- Create GitHub Action to automate generation
- Create output file directory if not existing
- Add warnings if there is an issue while updating the badge in a markdown file

## [1.2.1] 2023-12-05

- Upgrade all dependencies

## [1.2.0] 2023-08-04

- Fix: add requests in dependencies
- Upgrade dependencies

## [1.1.0] 2023-05-04

- Retry enhancements
  - Add 429 in codes
  - Update retry config ( 1, 2, 4, 8, 16, 32, 64, 128, 256, 512 )
- Upgrade dependencies

## [1.0.1] 2023-05-01

- Fix crash _ValueError: invalid literal for int() with base 10: '1\nRepository'_
- Upgrade dependencies
- Enable more linters in MegaLinter

## [1.0.0] 2023-06-04

- Add functionality for saving results to csv files, by @finlaymacklon in <https://github.com/nvuillam/github-dependents-info/pull/195>
- Upgrade dependencies

## [O.10.0] 2023-04-01

- Upgrade dependencies

## [O.9.0] 2023-02-05

- Add requests to requirements.txt by @edenlightning in <https://github.com/nvuillam/github-dependents-info/pull/127>
- Upgrade python dependencies

## [O.8.0] 2022-12-28

- New option `--markdownbadgecolor` to override default shields.io informational color
- Upgrade python dependencies

## [O.7.2] 2022-11-20

- Fix markdown hyperlink when package name contains arobase character
- Fix internal release CI

## [O.7.1] 2022-11-20

- Update documentation and add example of output markdown with angular/angular repo

## [O.7.0] 2022-11-17

- Fix cases when dependents count is superior to 1000 ([#27](https://github.com/nvuillam/github-dependents-info/issues/27))
- Internal CI
  - Fix release drafter
  - Update stale config
  - Remove useless greetings job

## [0.6.0] 2022-11-15

- New option `--mergepackages` to have all dependent repos in a single table in output markdown file
- Fix documentation

## [0.5.0] 2022-11-14

- Reformat json output to have `packages` and `all_dependent_repos` properties
- New option `--badgemarkdownfile` to insert/update an **Used by** badge in README.md or other markdown files between HTML tags `<!-- gh-dependents-info-used-by-start --><!-- gh-dependents-info-used-by-end -->`
- New option `--minstars` to filter repo with less than a number of stars
- Enhance documentation and add more examples
- Replace print() by logging python library

## [0.4.1] 2022-11-13

- Add version and downloads badges in README

## [0.4.0] 2022-11-13

- Fix documentation
- Fix CLI --repo argument

## [0.1.0] 2022-11-13

Initial version
