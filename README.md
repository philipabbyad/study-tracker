# study-tracker

A tiny interactive CLI for tracking daily progress against a plain-text
study schedule doc, instead of hand-editing checkbox markers or opening
the file just to see what's left.

## Usage

```
./study-tracker.sh /path/to/schedule.txt
```

Run `./study-tracker.sh --help` (or `-h`, with or without a file path) any
time for a quick in-terminal summary of the flags below.

See `example-schedule.txt` for a minimal example of the expected file
format (day headers, `[x]`/`[ ]` items, completion suffixes, and the
`Last updated:` line).

Day headers are `Weekday M/D/YYYY`, e.g. `Sat 1/2/2027`. Include the year so
a schedule can cross New Year; a header without one is assumed to be in the
current year. The year is left out of terminal output and the published page.

An item can optionally start with a bracketed tag, e.g. `[CS201] Part A:
...` — useful for a schedule that interleaves more than one course/subject,
since day headers can't be duplicated per calendar date, so items for
different courses on the same day share one day block and are told apart
by their tag. The tag is plain text to every mode except the published
page (see below), where it gets its own styling.

With no flags, it's read-only: a status snapshot printed to the terminal.
It never prompts and never writes to the file. It shows:

- **Progress**: `X of Y days completed (Z remaining)`, plus a pace label:
  `Behind by N day(s)` if any past day still has unfinished items
  (a partially-done overdue day counts the same as a fully untouched
  one, each is one day behind); otherwise `Ahead by N day(s)` if
  one or more *future* days are fully checked off, or just `Ahead` (no
  count) if a future day has some but not all items done; otherwise
  `On track`.
- **Overdue** (only if any past day still has unfinished `[ ]` items): a
  count plus the full day (every item, done and open both, not just
  what's left) for just the single oldest overdue day, to avoid a wall
  of text if you've fallen far behind.
- **Today** *or* **Next up** (never both): if today's date header
  (e.g. `Mon 8/24/2026`) exists and still has
  unfinished items, shows **Today** with the full day's items (done and
  open both). Otherwise — today's fully logged, or there's no header for
  today at all — shows **Next up**: the single nearest upcoming day
  (however far off) that still has unfinished items, with its full item
  list (done and open both, handy when you've already knocked out a few
  of that day's items ahead of time), or "Nothing upcoming." Use `--date`
  if you want to see multiple days at once.

### `--date`: peek at a specific day or range

To check a day or span of days directly, without scrolling through the
Progress/Overdue/Today/Next-up snapshot, pass `--date`. It takes one of
three forms (`M/D` or `M/D/YYYY`, no weekday prefix; without a year, the
current one is assumed):

```
./study-tracker.sh /path/to/schedule.txt --date "9/8"          # just that day
./study-tracker.sh /path/to/schedule.txt --date "9/8" "9/12"   # that date range, inclusive
./study-tracker.sh /path/to/schedule.txt --date 7               # next 7 days, starting today
```

Each matching day header prints in full (done and open items both, same
as the other snapshot sections), in file order. There's no Progress/pace
line here; it's just a focused listing of the day(s) you asked for. If
nothing in the schedule falls in that date or range, it says so instead
of printing nothing. `--date` is snapshot-only: combining it with `--log`
is an error.

## Logging progress: `--log`

```
./study-tracker.sh /path/to/schedule.txt --log
```

`--log` is the interactive, write-enabled mode. It walks through each
unchecked `[ ]` item and prompts:

```
[y]es / [s]kip / [q]uit
```

writing back `[x] <item> — completed on-time` on yes. `[s]kip` leaves the
item open to ask again later. Already-marked items are shown as "(already
logged)" and never re-prompted, so it's safe to run more than once a day.

**Catch-up:** before asking about today, it also scans every earlier day
header for unfinished (`[ ]`) items and walks through those first, oldest
first, using the same prompt. Each overdue day is previewed with its full
item list (done and open both) before you're walked through it; items
completed here are written back as `[x] <item> — completed late`, since
they're being logged after the day they were due. `q`/`Q` at any point
(catch-up or today) stops the whole run immediately, including skipping
today's prompts.

If the schedule file has a header line starting with `Last updated:`, it's
automatically rewritten to today's actual date whenever a run saves any
changes, no manual upkeep needed to keep that line trustworthy.

**Logging ahead:** once today's entry has been handled (whether you
logged items, skipped them, or it was already fully checked off), the
script checks for unfinished (`[ ]`) items on any day *after* today. If
there are none, it walks through them one
day at a time, oldest first, rather than dumping the whole list up front:
useful on a schedule with weeks or months of upcoming days. It shows the
next upcoming day's full item list (done and open both, so you can see
what you've already gotten ahead on) and prompts through the remaining
open items with the same `[y]es / [s]kip / [q]uit` prompt; once that day
is done, it asks
`Continue to <next day>? [y/n]` before showing the next day's items, so you
can stop at a clean day boundary once you've caught up to wherever you
actually left off reading. `q`/`Q` during an item still stops immediately,
same as elsewhere. Completions are written back as
`[x] <item> — completed early`, so you can tell at a glance (and later,
when judging how well you planned your pace) which items were done ahead
of schedule.

**Schedule complete:** if that same check finds no unfinished items left
anywhere in the whole schedule (not just today or upcoming), the run ends
with a congratulatory line instead of the usual save summary: `All tasks
complete. Nice work finishing the schedule!` if this run just logged the
last of them, or `No tasks left. Nice work, the schedule is complete!` if
everything was already checked off before the run started.

## Publishing a shareable snapshot

Whenever a `--log` run actually saves changes, it also renders the
schedule to a small static HTML page and pushes it to a separate site
repo, no extra step required. This is how a mentor or anyone else can
check progress via a link instead of being sent the file directly.

Configure it in `~/.study-trackerrc` (sourced automatically if present):

```bash
STUDY_TRACKER_SITE_DIR="$HOME/path/to/site-repo"    # git repo to publish into
STUDY_TRACKER_COURSE_LABEL="Computer Architecture"   # optional subtitle on the page
```

`STUDY_TRACKER_SITE_DIR` is required for publishing (there's no default;
if it's unset, publishing is skipped with a warning). It must be a git
repo that already deploys on push
(e.g. GitHub Pages, or any host wired to auto-deploy that repo's `main`
branch). The page is written to `study-tracker/index.html` inside it and
committed/pushed automatically; nothing is added to that repo's own nav
or home page, so the resulting URL (e.g.
`https://example.com/study-tracker`) is link-only: reachable if you
share it, not otherwise discoverable. `STUDY_TRACKER_COURSE_LABEL` is
optional; leave it unset for a plain "Study Tracker" title. For a schedule
that interleaves multiple courses via tags (see above), a useful value is
a key mapping each tag to its full name, e.g. `"CS201: Data Structures ·
MATH101: Calculus"`.

On the page, open items, on-time/early completions, and late completions
each render in a distinct color, so a completed-late item is visible at a
glance. The completion suffix itself renders as `· completed late` /
`· completed early` / `· completed on-time` — a separator plus the same
wording the `.txt` file stores, just with the em dash swapped for the
separator dot. If an item starts with a bracketed
tag, it renders as a small uppercase label ahead of the item text with no
color of its own — it just takes on whatever color the rest of the line
already has.

If publishing fails for any reason (`STUDY_TRACKER_SITE_DIR` unset, not
a git repo, offline, push rejected), it prints a warning and moves on:
your local schedule save already succeeded and is never rolled back or
blocked by a publish failure. A `--log` run therefore still exits 0 even
if its publish was skipped or failed — use `--publish` when you want the
publish result itself to be the exit status.

A publish that committed but failed to push (offline, for instance) is
picked up and pushed by the next publish. It is only reported as "already
up to date" when the page is genuinely on the remote, not merely
committed locally.

To publish manually (e.g. after a failed publish, or after editing the
schedule file by hand), use `--publish`:

```bash
./study-tracker.sh /path/to/schedule.txt --publish
```

It renders the page and publishes it, changing no completion status in
the schedule file, and says what it did:

```
Published to /path/to/site-repo/study-tracker/index.html (commit ec5ab08)
Published page already up to date: /path/to/site-repo/study-tracker/index.html
```

Its exit status reports the outcome, so it is safe to use from a script
or a cron job:

| Code | Meaning |
|------|---------|
| 0 | Published: committed and pushed |
| 1 | Nothing to do: the page on the remote is already current |
| 2 | Skipped: `STUDY_TRACKER_SITE_DIR` unset, or not a git repo |
| 3 | Failed: render error, or a git add/commit/push error |

`--publish` cannot be combined with `--log` or `--date`.
