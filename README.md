# Orbit — Space Exploration Quiz

A 10-question space exploration quiz in a single, dependency-free `index.html`.

## Features

- 10 questions covering the solar system, missions, telescopes and space pioneers
- Mission-control telemetry panel with a question counter and live score
- Progress bar
- Animated feedback: green for a correct answer, a red shake for a wrong one, plus a short fact after each question
- Results screen with an emoji reaction based on your score
- Mission debrief on the results screen listing each missed question with your answer, the correct answer and the fact
- Purple theme that follows your system's light/dark setting
- Keyboard accessible, screen-reader friendly, and respects reduced-motion preferences
- Keyboard shortcuts: press `A`–`D` or `1`–`4` to answer and `Enter` for the next question

## Run it

Open `index.html` in any modern browser. No server, build step or dependencies are needed.

## Live site

Play it at https://shakerg.github.io/space-quiz/. Every push to `main` deploys `index.html` to GitHub Pages through `.github/workflows/pages.yml`; pull requests run the build job only.

## Customize

Questions live in the `questions` array in the `<script>` block of `index.html`. Each entry has a `category`, `question`, four `answers`, the `correct` answer index and a `fact` shown after answering. The total of 10 is also hard-coded in a few places in the markup and script; see `.github/copilot-instructions.md`.
