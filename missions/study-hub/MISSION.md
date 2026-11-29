# Study Hub

## What was asked
A revision tool for cyber/IT studying: Pomodoro focus timer (25/5) with a session counter, a weekly study timetable to fill in around shifts, flashcards with know/don't-know scoring so weak cards return more often, an exam countdown, and a daily study streak. On-device only.

## What was built
One self-contained `index.html` (no libraries), with a stats strip (streak, sessions today, days to next exam) and five tabs:
- **Focus**: 25/5 timer (both adjustable), start/pause/skip/reset, progress bar, session dots, optional topic. Uses timestamps so it stays accurate with the screen locked; beeps and vibrates at the end.
- **Timetable**: Monday to Sunday blocks, marked as study or shift, sorted by time, today highlighted.
- **Cards**: add/flip cards, "Know it" / "Don't know" scoring. Cards are drawn at random weighted by how often you miss them, so weak ones come back more. Each card shows weak/learning/strong.
- **Exams**: add exams with dates, live days-to-go countdown.
- **Streak**: current and best streak, last 7 days of minutes, "I studied today" button.

All saved in localStorage (try/catch), with a wipe button. Nothing leaves the device.

## How to use
Add your exam dates and shifts first, then run focus sessions. Finishing a focus session counts the day towards your streak. Add flashcards as you study and grade them in the Cards tab.

## Ideas for v2
- Link cards to the hub's study guides, or import/export cards as JSON or CSV
- Long break after 4 sessions
- Per-topic time totals from the topic box
- Daily reminder notification
- Weekly study-hours target against the timetable
