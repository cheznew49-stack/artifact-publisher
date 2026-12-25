# Design system: codify and tidy the current look

## Intent
Pull the visual style out of the app into one browsable reference, so future pages
and agent-published work look consistent.

## Goals
- A private Design System artifact: color tokens for both themes, short scales for
  type, spacing and radius, live component previews, brief usage rules.
- Near-duplicate values merged into the scales.

## Non-goals
- A new visual direction.
- Changes to app code (`server.py`, `publish.py`, skills).

## Components
Header, filter pills, type badges, artifact row, context menu, snackbar, artifact bar.
Usage rules cover sketch pages too.

## Approaches
1. **Codify and tidy (chosen).** Keeps the look; inconsistencies are resolved in the system.
2. New visual direction. More change, and nothing asked for a different look.

Files in the repository were possible instead of the artifact; the artifact is browsable.

## Left to the builder
Scale values and which near-duplicates merge; each merge is recorded in the system.
