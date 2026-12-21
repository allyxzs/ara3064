# Contributing to ARA 3064 · Fantasy Guide · Treasures

Thank you for helping the Fantasy Guide lead better journeys. This project is a local-first, trilingual (EN/PT/ES) dreams & fantasy agent that lives in a single `index.html` page, with documentation in `docs/`, worked journeys in `examples/`, and checks in `tests/`.

## Ground rules

- **Local-first, always.** No accounts, no tracking, no network calls for core features. A traveler's prompts and saved journeys belong in their browser; any export must be explicit and user-initiated.
- **i18n parity EN/PT/ES.** Every user-facing string, guide section, and scenario summary must exist in English, Portuguese (pt-BR), and Spanish. If you add a prompt recipe in one language, add its counterparts in the other two in the same change.
- **Honest prices.** The Fantasy Guide's charm is candor: routes, guardians, and treasures always state their cost. New content should keep choices meaningful — two routes should differ in price and character, not just in scenery.
- **Single-file page.** Keep `index.html` self-contained (no build step, no external assets) so the agent works offline and on GitHub Pages exactly as it does from disk.

## Making a change

1. Edit `index.html` for agent behavior, `docs/guide.md` for the trilingual usage guide, or `examples/scenarios.md` for new journeys.
2. Keep the three READMEs (`README.md`, `README.pt-BR.md`, `README.es.md`) in sync when features change.
3. Run the checks before committing:

   ```bash
   node tests/run.mjs
   ```

   The test script verifies the page structure and the trilingual content. CI runs the same command on every push and pull request.
4. Write commit messages in the imperative mood, one topic per commit (for example, "Add marsh route to scenarios").

## Content quality bar

- Treasures should matter to someone: name who wants them and why, not just what they are worth.
- Guardians bargain; they do not merely block. Give them a want that can be negotiated.
- Companions need a flaw that can change the route, and guides need a voice that stays consistent across a journey.
- Offer the traveler real choices with different prices, and let turning back remain an honorable option.

## Reporting issues

Describe the journey you attempted, the language you used, and what the guide did instead of what you expected. A short prompt that reproduces the problem helps more than a long summary.
