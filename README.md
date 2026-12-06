# PhD Log

Daily log and weekly review for my PhD work, in plain markdown.

## Layout
- `daily/YYYY/YYYY-MM-DD.md` - one note per working day (weekends only if I work)
- `weekly/YYYY/YYYY-Www.md` - weekly review, ISO week (Mon-Sun)
- `templates/` - `daily.md` and `weekly.md`
- `threads/` - optional long-running notes per project, paper or chapter

## Rhythm
- **Daily:** dictate a rough dump to Claude (or edit the file by hand). Claude files it as `daily/YYYY/YYYY-MM-DD.md` from the template, and syncs tasks with Todoist.
- **Friday 16:30 (Athens):** weekly review is drafted from that week's daily notes plus Todoist (completed, overdue). I edit it afterwards.
- **Monday:** supervisor meeting. The "Next week" section of the weekly review feeds the prep.

## Todoist
- Tasks live in Todoist, the log records what happened and why.
- Task created from a log entry: add it in Todoist, not as a loose checkbox here.
- Completed tasks are mentioned under "Done" and counted in the weekly review.

## Conventions
- Dates are ISO (2026-12-06). Weeks are ISO (2026-W49).
- Keep daily notes short. Detail that will be reused goes into `threads/`.
- Commit messages: `daily: 2026-12-06`, `weekly: 2026-W49`.
