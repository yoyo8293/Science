# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A self-contained, single-file interactive quiz game for 4th-grade science (四年级科学·第一单元《植物的生长变化》). 50 questions (multiple choice + fill-in-the-blank) about plant growth, structure, and life cycles. All HTML, CSS, and JavaScript are embedded in one file — no build tools, dependencies, or server required.

## How to Run

Open `第一单元知识图库.html` directly in a browser. No server needed.

```bash
# On Windows:
start 第一单元知识图库.html
```

## Architecture

- **Single file**: `第一单元知识图库.html` — everything is in here.
- **CSS**: Warm botanical theme with rounded corners, flexbox layout, responsive breakpoint at 600px.
- **JS data**: Question bank built via `addChoice()` and `addFill()` helper functions, stored in a `QUESTIONS` array. Each question has `{type, text, options?, correct, explanation, synonyms?}`.
- **JS logic**: Game state tracked via `currentQuestionIndex`, `userAnswers[]`, `answerStatus[]`, `totalScore`, `timerInterval`. 20-second timer per question, auto-score on timeout. `recordAnswerAndScore()` handles both choice and fill-in grading (fill-in supports synonym matching). After all questions, a review screen shows per-question results with explanations.

## Adding Questions

Use the helper functions in the `<script>` block:

```js
// Multiple choice
addChoice("Question text?", ["A. Option1", "B. Option2", "C. Option3"], "B", "Explanation.");

// Fill-in-the-blank (synonyms array for fuzzy matching)
addFill("Question text?", "correct answer", "Explanation.", ["synonym1", "synonym2"]);
```

The `QUESTIONS.length` is used as the total count; no hardcoded `50` needed beyond the initial `new Array(50)` allocations in `restartGame()`, which should be updated if question count changes.
