---
name: AWS Cloud Practitioner Reviewer
description: Practice exams first, with every question drawn as a mark.
colors:
  paper: "#f2f0eb"
  paper-alt: "#e8e5dd"
  panel: "#fbfaf7"
  ink: "#0b0b0b"
  ink-body: "#2a2a28"
  ink-soft: "#5f5c57"
  rule: "#c7c3b9"
  rule-strong: "#1a1a1a"
  control: "#8b8780"
  signal-red: "#d62a28"
  block-red: "#d01d21"
  block-red-hover: "#b3000d"
  red-text: "#b8161b"
  green-text: "#1e6626"
typography:
  display:
    fontFamily: "Space Grotesk, system-ui, sans-serif"
    fontSize: "150px"
    fontWeight: 600
    lineHeight: 0.78
    letterSpacing: "-0.04em"
  headline:
    fontFamily: "Space Grotesk, system-ui, sans-serif"
    fontSize: "40px"
    fontWeight: 600
    lineHeight: 1.04
    letterSpacing: "-0.025em"
  title:
    fontFamily: "Space Grotesk, system-ui, sans-serif"
    fontSize: "24px"
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: "-0.015em"
  body:
    fontFamily: "Space Grotesk, system-ui, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.5
  figure:
    fontFamily: "IBM Plex Mono, ui-monospace, monospace"
    fontSize: "14px"
    fontWeight: 400
rounded:
  none: "0"
spacing:
  page: "40px"
  page-medium: "28px"
  page-small: "20px"
components:
  button:
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    height: "46px"
    padding: "0 20px"
  button-ink:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.paper}"
    rounded: "{rounded.none}"
    height: "46px"
  button-red:
    backgroundColor: "{colors.block-red}"
    textColor: "#ffffff"
    rounded: "{rounded.none}"
    height: "46px"
  button-red-hover:
    backgroundColor: "{colors.block-red-hover}"
  start-block:
    backgroundColor: "{colors.block-red}"
    textColor: "#ffffff"
    padding: "36px 40px"
---

# Design System: AWS Cloud Practitioner Reviewer

## Overview

**Creative North Star: "The Marked Answer Sheet"**

The app looks like a printed answer sheet that fills in as you study. It shares a family look with KnowFindErs and the author's portfolio (paper, ink, one red, square corners, thin rules) but owns its layout, its logo and its marks.

**Key Characteristics:**
- An ink bar across the top, never a sidebar.
- Every page splits into a narrow margin and a wide work area, divided by one vertical rule.
- A circle means right, a red square means wrong, an empty circle means not seen.

## Colors

Paper and ink, with one red that always means something. Values above are the Paper theme at laptop size. The Ink theme swaps the roles (background `#0b0b0b`, text `#f2f0eb`, red text `#ff7468`, bar `#242420`); both sets are CSS variables at the top of `index.html`.

### Primary
- **Signal Red** (#d62a28): wrong answers, flags and the current question.
- **Block Red** (#d01d21): the short-exam block and the "Review missed" button, with white text.

### Neutral
- **Paper** (#f2f0eb): page background. **Paper Alt** (#e8e5dd): hover and selected rows. **Panel** (#fbfaf7): fields and dialogs.
- **Ink** (#0b0b0b): headings, right answers, answered questions, the top bar.
- **Rule** (#c7c3b9) inside a section; **Rule Strong** (#1a1a1a) between sections.
- **Green Text** (#1e6626): correct answers in the review only.

### Named Rules
**The Red Means Something Rule.** Red is a wrong answer, a score under 70%, a flag, the current question, keyboard focus, or the main action. It is never decoration.

## Typography

**Display and Body Font:** Space Grotesk. **Figures:** IBM Plex Mono.

### Hierarchy
- **Display** (600, 150px, 0.78): exam sizes and the final score only.
- **Headline** (600, 40px): one per page. Study pages use 46px.
- **Title** (600, 24px): section names in the margin column.
- **Question** (500, 27px, 1.32): the exam question; 21px on phones.
- **Body** (400, 16px, 1.5): notes are 17px at 1.65, at most 700px wide.
- **Figure** (mono, 13 to 28px): the timer, counts, percentages and question numbers.

## Layout

Rows are a grid of `372px 1fr` with 40px padding, full width, separated by strong horizontal rules. The exam page splits in half: question left, answers right. At 1240px the margin narrows to 296px. At 900px everything stacks into one column and the menu moves to a bar at the bottom. From 1700px the type, marks and margin all go one size up, so large monitors are filled rather than left empty. Short landscape screens get a tighter start area.

## Elevation & Depth

Flat. There are no shadows; depth comes from rules and tone. The pause dialog covers the page completely so the question cannot be read.

## Shapes

Square corners and 1px rules. Circles appear only as marks, single-choice letters, list bullets and the logo. The logo is three circles and one red square.

## Components

### Buttons
46px tall, square, 1px border. Ink fill for the next step, red fill for the one main action, outline for everything else. Hover changes the fill only; focus is a 2px red outline.

### Navigation
The current tab takes the page color so it joins the page below it.

### Start Blocks
Two blocks with a giant number and the exam drawn as empty circles, one per question. One click starts the exam. While an exam is open the same two blocks show the time left and the circles already filled, with Return and Pause.

### Results
Current readiness is a large number beside 100 circles, ten to a row, with a red line under the seventh row for the 70% benchmark. It uses the last three exams; the five figures next to it (best score, overall accuracy, questions answered, exams taken, exams completed) use every saved exam. Figures sit in a ruled list, never in separate cards. Before the first exam everything reads zero and is never red.

### Exam History
One row per saved exam, newest first: name and time, its marks, the counts, the score and Review. An empty circle here is a question left blank. Five rows show until "Show all" is pressed.

### Question Sheet (signature)
One row per topic, one cell per question (13px, 17px or 21px by screen size): right, then wrong, then not seen. Weakest topics come first. Topics with under 5 answers are not ranked.

### Between Exams
The last row of the overview: the module to read next (the weakest topic once there is one) and two flashcards that turn in place.

### Question Strip
Numbered cells under the timer. Ink is answered, a red corner is flagged, a red bar is the current question. After the exam the same strip turns ink or red. On small screens it folds into "All questions".

### Answers
Full-width rows. A round letter means choose one; a square letter means choose several.

### Flashcards
One ruled sheet with no gaps. Turning a card wipes ink across it.

## Do's and Don'ts

### Do:
- **Do** start new pages from the margin-and-work split.
- **Do** use circle, red square and empty circle with the same meaning everywhere.
- **Do** show only the learner's saved results.

### Don't:
- **Don't** add a sidebar; that layout belongs to KnowFindErs and the portfolio.
- **Don't** add rounded cards, shadows, gradients or a second accent color.
- **Don't** use AWS logos or service icons as branding.
