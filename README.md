# Gaju · Board exam buddy

Gaju is a plush elephant who remembers every board exam date, admit card and chapter for you, and tells you what to study today.

**Live:** https://jaanavvi.github.io/NYPO/

Built for the NYPO 2026 Senior Track problem *Board Examination Countdown* (Grades 11–12).

---

## Why an elephant?

Elephants never forget. Gaju's whole job is to remember the dates, the chapters and your goal, so a stressed Class 12 student only has to show up and study. He greets you when you arrive, sets up your plan through a short chat, and checks in with a tip that fits your day: a paper tomorrow, chapters that slipped, or a streak worth keeping.

## What it does

| | |
|---|---|
| **Board presets** | Karnataka State Board (2nd PUC), CBSE Class 12 and CISCE ISC Class 12, with the 2027 subject-wise timetables, exam times and chapter lists already loaded. |
| **Live countdowns** | Days, hours, minutes and seconds to your next paper, plus a running countdown for every other paper. |
| **Important dates** | Practicals, pre-boards, admit card release, results and Exam 2, on one timeline. Add or edit any date. |
| **Your own exams** | Add any paper with a subject, date and time. Type a common subject and its chapter list fills itself in. |
| **Syllabus with confidence levels** | Tick a chapter once you've read it, then rate it: Basics, Practised or Exam-ready. Every chapter gets a target date, spread out before the exam with a revision buffer. |
| **Today** | A rule-based plan for the day. Subjects with the least time and the most work left come first, overdue chapters jump the queue, and the day before a paper becomes a revision day. Tapping Done moves the chapter up one level, and the list refills. |
| **Goals** | Your target board percentage, dream college and the percentage it asks for. A ring compares your exam strength to the target. |
| **Smart warnings** | Back-to-back papers, papers on the same day, subjects behind their target dates, and dates coming up in the next three days. |
| **Streaks and strength** | A daily study streak, and an exam-strength score per subject that counts every confidence level. |
| **Reminders** | The evening before each paper, two hours before it, on important dates, and a daily plan nudge at a time you choose. |
| **Calendar export** | One tap to add every paper and date to Google Calendar, Apple Calendar or Outlook (.ics), with alerts built in. |
| **Phone or desktop** | Auto-detects your screen. A switch lets you force the phone layout or the wide desktop layout on any device. |

Everything is saved in the browser, so your plan is still there after a refresh.

## How the plan works

1. Each chapter has a level from 0 (not started) to 3 (exam-ready).
2. Chapters that aren't started get target dates spread evenly from today to five days before the paper.
3. Each day has study blocks of about 90 minutes, sized from the hours you set.
4. Blocks go to the subject with the highest load: remaining levels ÷ days left, plus weight for overdue chapters and papers within two weeks.
5. Each task asks for the next step on that chapter: read it, solve questions on it, or do timed past-paper questions.

Exam strength is the share of all possible levels you've reached, so moving a chapter to Exam-ready counts more than just reading it.

## Exam dates

Board dates come from the official 2027 timetables published by KSEAB, CBSE and CISCE between October and November 2026. Dates that boards or schools haven't confirmed yet (admit cards, results, practicals at some schools) are marked as expected, and every date can be edited in the app. Always confirm against your board's official notice.

## Run it locally

It is a single HTML file with no build step.

```bash
git clone https://github.com/Jaanavvi/NYPO.git
cd NYPO
python -m http.server 8000
# open http://localhost:8000
```

Opening `index.html` directly in a browser also works.

## Files

| File | What it is |
|---|---|
| `index.html` | Gaju: the main app. |
| `classic.html` | The first version, a dashboard-style countdown planner that also covers entrance exams. |

## Built with

Plain HTML, CSS and JavaScript, the Nunito typeface and a hand-drawn SVG mascot. There are no frameworks and no trackers.

## Coming next

- Google sign-in, with progress synced across devices
- Leaderboards and study groups
- Entrance exams (JEE, NEET, CUET, KCET, COMEDK and more) alongside boards
- A weekly email digest of upcoming dates
- A built-in focus timer and links to trusted prep resources
