# Design System Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A private Design System artifact that codifies and tidies the look in `server.py`.

**Architecture:** Files under a scratch `project/` folder in the Design System type's format: `tokens.json`, `README.md`, one `components/bundle.css`, static HTML previews. A check script validates them before publishing.

**Tech Stack:** JSON, CSS, HTML; Python stdlib and Playwright for checks.

**Spec:** `docs/superpowers/specs/2026-12-25-design-system-design.md`

## Global Constraints
- Keep the current look; color values copied exactly from `STYLE` and `BAR_STYLE` in `server.py`.
- App code is not changed.
- Both `dark` (first, the app default) and `light` themes.

## Review Focus
- A component unreadable in the light theme (the artifact bar has no light values today).
- Text contrast below 4.5:1 inherited from the app: keep the value, flag it in the token's note.
- A long title or description overflowing the row or the bar.
- Narrow phone width clipping pills or the snackbar.
- A preview naming a token that does not exist.

### Task 1: Tokens, styles, previews, brand book
**Files:** Create (scratchpad) `project/{tokens.json,README.md,design-system.json}`, `project/components/{bundle.css,<Comp>/preview.html,<Comp>/README.md}`, `check.py`
**Produces:** token names = the app's CSS variable names without `--`; `radius-{sm,md,lg,pill}`, `space-{1,2,3,4,6,8,16}`, `control-{sm,md,lg}`; class prefix `ap-`.
- [ ] Write `check.py`: every `var(--x)` in CSS/previews is a token; every color token has both themes; renders each preview in both themes at 390px and 960px with no horizontal overflow.
- [ ] Write tokens, CSS, previews (Header, FilterPills, TypeBadge, ArtifactRow, ContextMenu, Snackbar, ArtifactBar, Cover; long-title case in ArtifactRow and ArtifactBar) and README (merged values listed; sketch page rules).
- [ ] Run `check.py`; expected: `OK`. Look at the screenshots.

### Task 2: Publish
- [ ] Create the artifact from the Design System type; publish the files, index last.
- [ ] List its files and confirm every planned path is there.
