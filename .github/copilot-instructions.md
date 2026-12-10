# Copilot instructions for space-quiz

## Project rule

Keep the app a single, dependency-free `index.html` (inline CSS and JS, no build step, no server, no external assets or CDNs). It must keep working when opened directly via `file://`.

## Running and testing

There are no build, lint, or test commands. Open `index.html` in the integrated browser and smoke-test by hand: keyboard navigation, score updates, correct/incorrect feedback, the progress bar, and the results screen. Check both light and dark system themes.

## Architecture

- `<style>` → `<main>` markup → `<script>`, all in `index.html`.
- `questions` array in the script is the only data source. Each item: `{ category, question, answers: [4 strings], correct: <index>, fact }`.
- State is four globals: `current`, `score`, `answered`, and `missed` (`{ item, selected }` for each wrong answer, rendered by `renderDebrief()` on the results screen).
  - `renderQuestion(focus)` rebuilds the answer buttons and resets feedback.
  - `selectAnswer(index)` scores, marks buttons `.correct`/`.wrong`, shows the fact in `#feedback`, and enables `#next`.
  - The `#next` handler advances or swaps `#quiz` for `#results` (emoji, title, message chosen by score thresholds 8 and 5).
  - `#restart` resets state.
  - A document `keydown` listener maps `A`–`D` / `1`–`4` to `selectAnswer(index)` while unanswered, and `Enter` to `#next` after answering (skipped when a button has focus, since it activates natively). It ignores Ctrl/Cmd/Alt combos and the results screen. Answer buttons carry matching `aria-keyshortcuts`; the `.hint` in `.card-footer` advertises the keys.
- The question count of 10 is also hard-coded outside the array: `<progress max="10">`, the `/ 10` unit in the stats readout, the `of 10` progress text, and the `/ 10` results total. Update all of them if the count changes.

## Conventions

- **Theming:** all colors are CSS custom properties on `:root` (dark is the default), overridden in the `@media (prefers-color-scheme: light)` block. Any new color variable must get a value in both places. The palette is purple; correct = `--green`, wrong = `--red`.
- **Accessibility:**
  - Build DOM with `createElement`/`textContent`, never `innerHTML`.
  - Decorative elements get `aria-hidden="true"`.
  - `#feedback` is an `aria-live` status region.
  - Focus moves to the question heading, `#next`, or the results title on each transition.
  - Text must meet WCAG AA contrast (≥ 4.5:1) in both themes.
- **Motion:** animations (`shake` for wrong, `celebrate` for correct, the score `bump`, the telemetry `blink`/`sweep`) are disabled by the `prefers-reduced-motion` rule. Keep new animations covered by it. Re-triggering a CSS animation uses the remove-class → `void el.offsetWidth` → add-class pattern.
- **Style:** sans-serif body at 15px in a narrow centered column. The stats row (`.stats`) is a "mission telemetry" console: hex-pattern SVG data URI (`--hex`, one per theme), monospace tabular numerals, and decorative corner brackets. Keep panels in this mission-control, spacey style.
