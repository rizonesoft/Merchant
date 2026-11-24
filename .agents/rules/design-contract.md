---
trigger: always_on
---
# Design Contract Rule

## Contract
- Authoritative UI contract: `design/SPEC.md` and reference pages in `design/interface/README.md` (`design/interface/counter/sell.png`, `design/interface/daylight/sell.png`).

## Tokens and icons
- Design tokens and screen specs live in `design/SPEC.md` and `design/interface/README.md`.
- Brand icons live in `assets/brand/merchant-icon.svg` and `assets/brand/README.md`.

## Never
- Never add raw `#RRGGBB` or `0xRRGGBB`, hardcoded `rgb()` or `ColorF`, or literal spacing, radius, or font size where a design token exists.
- Never add an inline unmanaged SVG, an emoji as an icon, or an unapproved backdrop.

## Static lint
- Run `python scripts/design-lint.py` (`strict` mode, `.conclave/design-lint.json`, enforced by `scripts/hooks/pre-commit`).

## Rendered check
- No built-app render command exists today (`scripts/render-design.py` renders HTML design references only); each surface section must build or name its own rendered check.
- Planned headless screen renderer for built-app tests: `D00 T01 §2` in `todo/00-foundation/TODO-01-build-and-checks.md`.
