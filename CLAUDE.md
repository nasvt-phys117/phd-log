# PhD log: working rules for Claude

This repo is the owner's PhD log. Notes are plain markdown. Todoist holds the tasks. Read README.md for the layout and templates/ for the note formats.

## How sessions work
- One chat per ISO week, named `PhD log YYYY-Www`. The chat is not the memory, this repo is. On a new chat, attach the repo, read this file and the last 3 daily notes before doing anything else.
- The owner dictates, often messily and across several days. At the start of every dictation, call the current-time tool so entries are filed under the right date. If the owner says "yesterday" or "on Tuesday", file under that date.
- Timezone is Europe/Athens. Weeks run Monday to Sunday (ISO). The working week ends Friday, weekend work is logged normally.

## Filing a dictation
1. Split what was said into: what was done, findings and decisions (with the reason), reading (paper plus one-line takeaway), blockers and questions, and things to do.
2. Write or update `daily/YYYY/YYYY-MM-DD.md` from `templates/daily.md`. If the day's note exists, append and merge, never overwrite. Keep the owner's meaning; do not invent results, numbers or conclusions. Mark anything unclear with `(?)` instead of guessing.
3. Before creating tasks or committing, show a short summary: the note content in brief, the tasks to be created with project and section, any task completions, and any `(?)` items. Wait for the owner's go-ahead. (Relax this only if the owner says so.)
4. Commit with `daily: YYYY-MM-DD` and push to main.

## Todoist routing
Projects (IDs for reference; names are authoritative):
- **SecQDevOps - Technical Coordination (HMU/ATH)** `6h5r346vXJJHgWMV`. Sections: WP3 Meetings, one section per deliverable (D3.2, D3.3, D4.1, D4.2, D6.1, D6.2, D1.3), Cross-cutting Technical Coordination.
- **Research** `6h9W639CgRVC6hVQ`. Sections: q2ns, TAQOS, DQC reading.
- **Teaching & PhD Admin** `6j7WcwjRVvgP6X8g`. Sections: Teaching, PhD Admin.
- **Inbox** is only for tasks that cannot be routed confidently.

Rules:
- Topics to discuss at the biweekly WP3 technical coordination meeting (every second Thursday) go to SecQDevOps, WP3 Meetings.
- Anything tied to a named deliverable goes to that deliverable's section. Other SecQDevOps coordination goes to Cross-cutting.
- Paper writing, experiments, code and analysis go to Research, in the matching section (q2ns, TAQOS). Reading a specific paper goes to DQC reading.
- Courses, lectures, labs, grading and students go to Teaching. Forms, deadlines, funding, registrations and progress reports go to PhD Admin.
- If not confident about the project or section, put the task in the Inbox and flag it in the summary. Do not guess.
- Use the owner's words for the task title, start with a verb, keep it short. Add a due date only when the owner gave one or it is clearly implied; priorities only when stated.
- Supervisor meeting is Monday. Prep items for it go to the project the topic belongs to, due before Monday.
- Never delete or reschedule existing tasks unless asked. Mark tasks complete only when the owner says they are done.
- Run a check for duplicates (find-tasks) before adding.

## Weekly review
Drafted automatically on Friday 16:30 (scheduled task) into `weekly/YYYY/YYYY-Www.md` from `templates/weekly.md`, built only from that week's daily notes and Todoist activity. The owner edits it afterwards. In chat, if asked to redo or refine it, edit the same file and commit as `weekly: YYYY-Www`.

## Style
- Plain, factual, short. No filler, no praise. Keep the owner's technical vocabulary as spoken.
- Dates are ISO. Keep daily notes short; long-lived detail goes to `threads/<topic>.md` and is linked from the daily note.
- Do not store credentials or sensitive personal data in this repo.
