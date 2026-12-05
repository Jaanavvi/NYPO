<div align="center">

<img src="assets/gaju.svg" alt="Gaju, a plush baby elephant holding a pencil" width="180">

# Gaju

### Your board exam buddy

Gaju is a plush elephant who remembers every board exam date, admit card and chapter,<br>and tells you exactly what to study today.

<a href="https://jaanavvi.github.io/NYPO/"><img src="https://img.shields.io/badge/Open%20Gaju-live%20app-2C5877?style=for-the-badge&labelColor=1D2530" alt="Open Gaju"></a>

<img src="https://img.shields.io/badge/Karnataka%20PUC-2027-46A05A?style=flat-square" alt="Karnataka PUC 2027">
<img src="https://img.shields.io/badge/CBSE-Class%2012-2C5877?style=flat-square" alt="CBSE Class 12">
<img src="https://img.shields.io/badge/ISC-Class%2012-2C5877?style=flat-square" alt="ISC Class 12">
<img src="https://img.shields.io/badge/works%20on-phone%20%26%20desktop-F0B43C?style=flat-square" alt="Works on phone and desktop">
<img src="https://img.shields.io/badge/HTML%20%C2%B7%20CSS%20%C2%B7%20JS-one%20file-1D2530?style=flat-square" alt="One HTML file">

Built for **NYPO 2026 · Senior Track · Board Examination Countdown**

</div>

---

<table>
<tr>
<td width="120" align="center"><img src="assets/gaju-happy.svg" alt="Gaju smiling" width="100"></td>
<td>

**Why an elephant?** Elephants never forget. Gaju remembers the dates, the chapters and your goal, so a stressed Class 12 student only has to show up and study. He says hello when you arrive, sets up your plan through a short chat, and checks in with a line that fits your day: a paper tomorrow, a chapter that slipped, or a streak worth keeping.

</td>
</tr>
</table>

## A quick look

<table>
<tr>
<td align="center"><img src="assets/phone-1-hello.png" width="230" alt="Gaju says hello"><br><sub><b>Gaju says hello</b></sub></td>
<td align="center"><img src="assets/phone-2-goal.png" width="230" alt="Setting a board goal"><br><sub><b>Set your goal</b></sub></td>
<td align="center"><img src="assets/phone-3-today.png" width="230" alt="Today's plan with countdown"><br><sub><b>Countdown and today's plan</b></sub></td>
</tr>
<tr>
<td align="center"><img src="assets/phone-4-syllabus.png" width="230" alt="Syllabus with progress"><br><sub><b>Syllabus and strength</b></sub></td>
<td align="center"><img src="assets/phone-5-confidence.png" width="230" alt="Confidence levels"><br><sub><b>How confident are you?</b></sub></td>
<td align="center"><img src="assets/phone-6-dates.png" width="230" alt="Every important date"><br><sub><b>Every important date</b></sub></td>
</tr>
</table>

<p align="center"><img src="assets/desktop-today.png" width="860" alt="Gaju on a laptop"><br><sub><b>On a laptop, the same plan spreads into two columns</b></sub></p>

## What Gaju does

| | Feature | What you get |
|:-:|---|---|
| 🗓️ | **Board presets** | Karnataka State Board (2nd PUC), CBSE Class 12 and ISC Class 12, with the 2027 timetables, paper times and chapter lists already loaded. |
| ⏳ | **Live countdowns** | Days, hours, minutes and seconds to your next paper, plus a running clock for every other paper. |
| 📌 | **Important dates** | Practicals, pre-boards, admit cards, results and Exam 2 on one timeline. Add or edit anything. |
| ✏️ | **Your own exams** | Add any paper with a subject, date and time. Type a common subject and its chapter list fills itself in. |
| 📚 | **Syllabus with confidence levels** | Tick a chapter once you've read it, then rate it: **Basics**, **Practised** or **Exam-ready**. Every chapter gets a target date. |
| ☀️ | **Today** | A daily plan sized to the hours you said you can study. The most urgent subject comes first, overdue chapters jump the queue, and the day before a paper becomes revision day. Tap **Done** and the chapter levels up. |
| 🎯 | **Goals** | Your target board percentage, dream college and the percentage it needs, with a ring that tracks your exam strength against it. |
| ⚠️ | **Smart warnings** | Back-to-back papers, papers on the same day, subjects falling behind, and dates in the next three days. |
| ⏱️ | **Focus timer** | Start a timer from any task. It keeps counting across tabs and refreshes, and logs your study minutes. |
| 🏆 | **Weekly board** | *"Someone aiming for BITS Pilani has studied 48 h this week. What about you?"* Students join if they want to, and show up only by their goal, never their name. Hours reset every Monday. |
| 🔥 | **Streaks** | A daily study streak in the top bar, and exam strength for every subject. |
| 🔔 | **Reminders** | The evening before each paper, two hours before it, on important dates, and a daily nudge at a time you pick. |
| 📆 | **Calendar export** | Add every paper and date to Google Calendar, Apple Calendar or Outlook (.ics) with alerts built in. |
| 📱 | **Phone or desktop** | Picks the right layout for your screen, with a switch to force phone or desktop view. |
| 🔐 | **Sign in and sync** | Continue with Google or a sign-in link by email, and your plan follows you to any device. Or try it without an account. |

Your plan is saved in the browser, so it's still there after a refresh.

## How the plan works

<table>
<tr><td>

1. Every chapter has a level: **0** not started, **1** Basics, **2** Practised, **3** Exam-ready.
2. Chapters you haven't started get target dates, spread from today to five days before the paper.
3. Your study hours become blocks of about 90 minutes.
4. Each block goes to the subject with the most work per day left, with extra weight for overdue chapters and papers within two weeks.
5. Each task asks for the next step on its chapter: read it, solve questions on it, or do timed past-paper questions.

**Exam strength** is the share of all levels you've reached across your syllabus, so moving a chapter to Exam-ready counts more than just reading it.

</td></tr>
</table>

## Exam dates

Board dates come from the official 2027 timetables published by **KSEAB**, **CBSE** and **CISCE** in October and November 2026. Dates not yet confirmed by the board or your school (admit cards, results, some practicals) are marked *expected*, and every date can be edited in the app. Always check your board's official notice.

## Run it yourself

No build step, no install: it's a single HTML file.

```bash
git clone https://github.com/Jaanavvi/NYPO.git
cd NYPO
python -m http.server 8000
# then open http://localhost:8000
```

| File | What it is |
|---|---|
| `index.html` | Gaju, the main app |
| `classic.html` | The first version: a dashboard-style countdown that also covers entrance exams |
| `assets/` | Gaju artwork and screenshots |

## Coming next

- [x] Progress synced across devices
- [x] A weekly study-hours board
- [ ] Study groups with friends
- [ ] Entrance exams (JEE, NEET, CUET, KCET, COMEDK) alongside boards
- [ ] A weekly email digest of upcoming dates
- [ ] Links to trusted prep resources

<div align="center">
<br>
<img src="assets/gaju-head.svg" alt="" width="70">
<br>
<sub>Plain HTML, CSS and JavaScript · Firebase sign-in · Supabase for sync and the weekly board · Gaju drawn in SVG</sub>
</div>
