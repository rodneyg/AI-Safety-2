# Changelog

These entries describe fixes recorded in the repository’s [deployment patches](deployment-fixes/).

## 2026-12-02

### Fixed

- “Trigger Words Detected” in the context visualization now counts matching trigger words, once per message. It previously divided the boundary level by 10, so one 5% trigger showed 0. The “Current Context” label no longer runs past the canvas edge. [PR #15](https://github.com/rodneyg/AI-Safety-2/pull/15)

## 2026-11-30

### Fixed

- The production chat input now has an accessible name for screen readers. [PR #12](https://github.com/rodneyg/AI-Safety-2/pull/12)

## 2026-11-29

### Fixed

- Messages in the production snapshot now have a 500-character limit, with a live character count and validation before submission. [PR #10](https://github.com/rodneyg/AI-Safety-2/pull/10)

## 2026-11-22

### Fixed

- Long strings without spaces now wrap inside chat bubbles, so messages stay readable on small screens. [PR #5](https://github.com/rodneyg/AI-Safety-2/pull/5)

## 2026-11-21

### Fixed

- The browser tab now reads “Boundary Erosion | SafeLab,” and the page description explains how the simulator works.
- Reset Context now clears the boundary alert and prevents delayed replies and alert timers from the previous conversation from affecting the new one.
- The accessibility patch adds screen reader labels for Scenario Selection and Send message, and improves contrast for the empty chat prompt, sent messages, and context metrics. [PR #3](https://github.com/rodneyg/AI-Safety-2/pull/3)

The metadata and reset fixes are recorded in the deployment patch from [PR #1](https://github.com/rodneyg/AI-Safety-2/pull/1).
