<!-- markdownlint-disable -->

# Hardening Report: jcs090218--setup-emacs/v3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **jcs090218--setup-emacs/v3** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml composite steps reference actions by mutable branch rather than a full 40-char commit SHA: 'uses: purcell/setup-emacs@master' and 'uses: jcs090218/setup-emacs-windows@master'.

Locations:

- `action.yml:11`
- `action.yml:15`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned purcell/setup-emacs to 34c6ded44899fd1bf74d2889558befd1750e61a7 and jcs090218/setup-emacs-windows to 3ad415b5f6575fe0bb8218cb35c199a93b1fb833 (both resolved from master), with '# master' comments.

