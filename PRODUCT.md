# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack
Existing: one self-contained static `index.html` (inline CSS and JavaScript, no build step, no backend), hosted on GitHub Pages and AWS S3.

## Users
People preparing for the AWS Certified Cloud Practitioner exam (CLF-C02), studying at their own pace. The project is also a portfolio piece: recruiters and engineers open it to judge the author's work. (Confirmed by the owner.)

## Product Purpose
Practise exam questions under time, learn which topics are weak, then read or drill those topics. The first thing a visitor should do is start or repeat a practice exam. (Confirmed by the owner.)

## Positioning
The notes and flashcards explain each AWS service by comparing it with something the author already knew (Windows Server tools, Outlook/Exchange, a microwave), next to a 591-question bank that runs entirely in the browser.

## Operating Context
- Short exam: 20 questions, 30 minutes. Full exam: 65 questions, 90 minutes. Pause an exam to resume, finish, or discard the attempt.
- Review shows the correct answers and saved flags, with filters for right, missed, and flagged questions.
- Sessions are long and reading-heavy. The exam has a running timer.

## Capabilities and Constraints
- 591 questions (155 with more than one correct answer, one of which has three), 73 flashcards in 14 categories, and 13 study modules. The app uses the answer key to determine how many choices a question requires.
- Questions are tagged to modules 1, 2, 5, 6, 7, 9, 10, 11 and 12. Modules 3, 4, 8 and 13 have no tagged questions.
- Progress is stored in `localStorage` under `examHistory`, last 10 exams only. Existing saved history must keep working.
- 70% is the practice benchmark used in the app. It is not an official AWS passing score.
- Study notes and questions are the author's content; their wording is not changed by design work.
- No accounts, no server, no tracking. Must keep working as a static file on S3 and GitHub Pages.

## Brand Commitments
Name: AWS Cloud Practitioner Reviewer. Not affiliated with AWS, so no AWS logos or official service icons as branding.

## Evidence on Hand
The question bank, flashcards and module notes in `index.html`. There are no testimonials, user counts, pass rates or endorsements, and none may be invented.

## Product Principles
1. The exam comes first; everything else answers "what should I study next?"
2. Show the learner's real results, never an invented readiness figure.
3. Reading comfort beats decoration on questions and notes.
4. The app keeps a family look with KnowFindErs and the portfolio, with its own layout and mark.

## Accessibility & Inclusion
Keyboard operable, visible focus, reduced-motion support and WCAG AA contrast.
