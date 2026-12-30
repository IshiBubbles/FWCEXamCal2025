# Family Calendar: handover notes for another AI assistant

Use this file to pick up the family calendar work from the Claude Code sessions. Paste it in as the first message and keep it open as a reference.

## 1. What this is

- One master iCalendar file, `Exam_Timetable_2025.ics`, in the GitHub repo `IshiBubbles/FWCEXamCal2025` on the **`main`** branch.
- Two iPhones subscribe to it through the raw URL (the user and their wife): `https://raw.githubusercontent.com/IshiBubbles/FWCEXamCal2025/main/Exam_Timetable_2025.ics`
- Whatever is committed to `main` goes live on the phones. Edits on other branches do nothing.
- This one file holds everything: exams, school dates, kids' fixtures, family events, the shift pattern and the European Athletics Championships (EAC) sessions.
- `Shift_Pattern.ics` is an old file whose 679 events were merged into the master. It is due to be deleted, and nothing should be added to it.
- `docs/EAC.pdf` is the source timetable for the EAC 2026 sessions.

## 2. How the user works

- They send a short instruction or a screenshot (an email, a fixture notification, a flyer). The assistant adds or edits events and pushes to `main`.
- When they say "diary" or "calendar", they mean this file.
- Dates are normally 2026 or 2027 (the current school year). If the day or date is missing, ask.
- If a duration isn't given, assume 2 hours for fixtures and parties and 1 hour for appointments, then say so in the reply.
- Keep replies short: what changed, and what clashes if any.
- Clashes: report them when asked. For some events the user says "clashes don't matter".

## 3. Family and recurring names

- **Fraser**: plays U18 football for Winchester City FC U18 Black (Division Two, City of Southampton Youth Football League). Fixtures are mostly on Sundays. He is also looking at apprenticeships and careers for a September 2027 start.
- **Heidi**: Year 9 at KES. Doing DofE Bronze.
- **Quinn**: Year 7 at KES. Plays for Solent Kestrels U12 Mixed basketball (Aspire South programme), usually on Saturdays or Sundays. Entries use the `Quinn ...` prefix.
- **Imma**: a family member whose own events use the `Imma - ...` prefix (trips, a wake, a Christmas party). Ask the user if you need more than that.
- **Shifts**: the user's work shift pattern (section 6).
- School abbreviations: KES (school term dates and INSET days), Springhill (earlier school), TSK, Barton Peveril.

## 4. iCal rules for this file

The file has no `UID`, no `PRODID` and no `VTIMEZONE` blocks, and it still works on iOS. Do not change that style. Every event is exactly this shape:

```
BEGIN:VEVENT
SUMMARY:Title
DTSTART;TZID=Europe/London:20261128T163000
DTEND;TZID=Europe/London:20261128T183000
LOCATION:Venue (optional)
DESCRIPTION:Details (optional)
END:VEVENT
```

- **Header:** `BEGIN:VCALENDAR`, `VERSION:2.0`, `CALSCALE:GREGORIAN`, `METHOD:PUBLISH`. The footer is `END:VCALENDAR`.
- **Timed events:** `DTSTART;TZID=Europe/London:YYYYMMDDTHHMMSS`, with `DTEND` in the same form. An event that runs overnight ends on the next date, for example 6pm to 1am.
- **All-day events:** `DTSTART;VALUE=DATE:YYYYMMDD` and `DTEND;VALUE=DATE:YYYYMMDD`. `DTEND` is the day after the last day, so the 19-20 June 2027 expedition is `DTSTART 20270619`, `DTEND 20270621`.
- **Line breaks inside DESCRIPTION:** write `\n` on a single line, as the EAC sessions do. Do not put real newlines in the file.
- New events go just before `END:VCALENDAR`. The order of events in the file doesn't matter.
- Fixtures use the title `Home team vs Away team`, with the venue in `LOCATION` and `DESCRIPTION:Fraser football fixture - ...`.
- Quinn's basketball is titled `Quinn U12 Mixed - HOME/AWAY vs Opponent`, with the description `Quinn basketball - U12 Mixed Conference`.

### Lessons from earlier problems

1. **Every event must have `BEGIN:VEVENT`.** One missing line (for "Quinn Parent Face to face Meeting") made iOS silently ignore the whole feed and the calendar stopped refreshing. After any edit, count `BEGIN:VEVENT` against `END:VEVENT`; they must match.
2. **iOS subscribed calendars ignore `VALARM`.** Reminders therefore have to be separate events. Example: a 12-hour reminder for a 7pm webinar is a short entry at 07:00 the same day titled `REMINDER: ...`. A 15-minute reminder is a 5-minute entry 15 minutes before the start.
3. **Commit to `main`, not a feature branch.** Several earlier edits landed on a feature branch by mistake and the phones never changed. Run `git status` before committing, and confirm the push says `main -> main`.
4. **Check the existing entries before adding.** An event that looks new may already be in the file under a different title (a duplicate "Quinn parents evening" was added once). Search for the date and the opponent or person first. If an event has moved, change the existing entry instead of adding a second one.

## 5. Handling fixture and event changes

The league emails say `From: <old date/time/venue>  To: <new date/time/venue>`. For each one:

1. Search the file for the old date and the team name.
2. Change the existing event's date, time and venue.
3. Keep the same duration (2 hours).
4. If the old fixture isn't in the file, say so and add it as a new event. It may have been moved before without a notice.

Venue names in the notifications often end in `#1`. They are written as `Charters Community Stadium #1`, `Hiltingbury Recreation Ground #1` and `Hampshire County Council Sports Ground #1`.

## 6. Shift pattern

- Three rotating shifts in a 21-day cycle, one timed entry per working day, 08:00-09:00 on each day. The title and description are both `Shift A`, `Shift B` or `Shift C`.
- **Shift A:** 7 days, Friday to the following Thursday.
- **Shift B:** 5 days, Monday to Friday.
- **Shift C:** **2 days**, Monday and Tuesday. (An earlier version had the wrong length and was corrected.)
- The pattern starts with Shift A on Friday 21 March 2025, then B, C, A, B, C and so on.
- The file currently has 679 shift entries, ending with Shift A on 30 December 2027. To extend it, continue the cycle from that date.
- The shift entries are the largest part of the file (about 3,000 lines in the middle). Don't rewrite them by hand; generate any new ones with a script.

## 7. Current state (as of this handover)

- About 850 events. Latest edits: Hawks fixture moved to 21 Feb 2027, Quinn's parents evening on 12 Jan 2027 set to 18:00-20:00, Mother's NHS appointment on 5 Dec 2026.
- Recently added themes: Quinn's basketball fixtures to 6 Mar 2027 (some venues "TBC"), Fraser's league and cup fixtures to spring 2027, DofE dates for Heidi (practice 30-31 March 2027, qualifying 19-20 June 2027), the Promega Christmas party (17 Dec 2026), and several webinars.
- Open items: venues for Quinn's Surrey Rams, Worthing Blue, Cobham and Brighton Cougars games.
- The 100-day plan was to delete `Shift_Pattern.ics` around 31 August 2026 or later once the merged file is trusted.

## 8. Doing it from another assistant

A chat assistant can't push to GitHub unless it has a GitHub connection. Without one, the safe workflow is:

1. Give the assistant this file and (if it can take uploads) the current `Exam_Timetable_2025.ics`.
2. Ask it to return only the new or changed `VEVENT` blocks, in the format above.
3. Paste the blocks into the file in GitHub (edit in the web UI), above `END:VCALENDAR`, and commit directly to `main`.
4. After committing, open the raw URL to check it loads. Pull to refresh in the iPhone calendar; subscribed calendars can take several hours to refresh by themselves.

Ask the assistant to double-check that every block starts with `BEGIN:VEVENT`, ends with `END:VEVENT`, and uses the right year.

## 9. Separate project: Daily15 app

A small installable web app (`daily15-app.zip`: `index.html`, `manifest.webmanifest`, `sw.js`, and icons at 180, 192 and 512 px). It's not part of the calendar. To publish it: make a new public GitHub repo called `daily15`, upload the six files to the repo root (not the zip), turn on GitHub Pages from `main` and `/ (root)`, then open `https://ishibubbles.github.io/daily15/` in Safari and use Share > Add to Home Screen. The Claude Code session couldn't create that repo itself, so that part is manual.
