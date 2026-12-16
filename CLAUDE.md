# Pace Card

A static page that turns an erg test result into target splits, watts, training zones, heart-rate ranges and stroke rates. No build step, no backend. Tests are saved in the rower's own browser (`localStorage`). Deployed on Vercel from `main`. See `README.md` for what the page does and how each number is worked out.

## Layout

- `public/pace.js`: all the math and the saved-state check (`restoreState`). Pure functions, no DOM.
- `public/app.js`: the page: rendering, events, saving, coach links.
- `public/index.html`, `public/styles.css`, `public/sw.js` (service worker, network first).
- `test/pace.test.js`: tests for everything in `pace.js`.

## Commands

- `npm test`: run the tests (Node 20 or later). CI runs the same on every pull request and push to `main`.
- `npm run dev`: serve `public/` at http://localhost:5173.

## Rules

- Math goes in `public/pace.js` with a test that pins a worked value. `app.js` only displays it.
- Every formula, zone band, heart-rate band and stroke rate is listed in the README's tables, with its source, how strong that source is, and the range it holds for. Change the README in the same change as the code.
- Before adding or changing a formula, zone band or threshold, run the praxis `formula-check` skill (proposed mode) and link what it found in the PR.
- Not a doctor: the page gives no medical advice. Heart-rate ranges stay a rough guide from % of a max HR the rower types in; never estimate max HR from age.
- Saved data is checked field by field on load (`restoreState`). A failure to read or save is shown to the rower, never swallowed.
- Plain writing in user-facing text. No em dashes.

## Studio

Record: none. Division: fitness. Decisions go in the PR description; a standing rule goes in this file.
