# Accept supported CPython 3.15 patch releases in Chief CI

**Date:** 2026-12-23
**Branch:** `fix/ci-python-runtime`

## Problem

Chief declares Python `>=3.15,<3.16`. On a fresh checkout, uv creates the
project virtual environment before the init command runs. CI selected CPython
3.15.3 within that range, but the runtime test required exactly 3.15.2.

## Approach

**Tests:** code (failing test first)

Reproduce the failure using a real CPython 3.15.3 virtual environment. Check
that the virtual environment uses CPython, the 3.15 release series, and a final
release. This keeps the check aligned with the supported range and excludes
prereleases.

## Changes

- Update the Chief runtime test to inspect the interpreter implementation,
  major and minor version, and release level.

## Verification

- The focused Python test module reproduced the 3.15.3 vs 3.15.2 assertion.
- All 8 focused tests passed after the change on CPython 3.15.3.
- `./olib/scripts/orunr py test-all --full` passed on CPython 3.15.3.
- `./olib/scripts/orunr js test-unit` passed all 1,345 tests with dedicated
  browser and Storybook API ports after local Chromium stalls.
- `./olib/scripts/orunr js lint` and `./olib/scripts/orunr js tsc` passed.

## Review

| # | Severity | Status | Location | Finding | Notes |
|---|----------|--------|----------|---------|-------|

## Links

- [Failing CI run](https://github.com/oivindloe/chief/actions/runs/51430916064)

- [Pull request](https://github.com/oivindloe/chief/pull/82)
