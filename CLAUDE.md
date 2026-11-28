# Écoute — working rules

Listening tracker for French and English: a Chrome extension, an Anki add-on,
Apple/Spotify podcast trackers, all writing into one Supabase table
(`listening_sessions`). Vocabulary is in `CONTEXT.md`; the data model and the
streak rules are in `README.md`. The extension runs on two laptops through git.

These rules come from the bugs this project actually had. Each one names the
kind of mistake it prevents; the commit history has the full stories.

## How bugs get found, and how to chase one

Bugs show up as a wrong number: a streak that dropped, a session split into
sixty rows, a total that looks too high. The number is the evidence. Work it
down to rows before touching code.

1. **Query the live table.** URL and publishable key are in
   `extension/config.js`. Fetch with `order=created_at.asc,id.asc` and page
   with `limit`/`offset` until a page comes back short. Supabase silently caps
   every response at 1000 rows, and paging without a stable order skips or
   repeats rows.
2. **Find the exact rows and the exact day** that produce the wrong number.
   Recompute the number with the real code (`require('./extension/rules.js')`)
   over the real rows. Don't reason about what it probably does.
3. **Explain every row** before calling something a bug or a duplicate. Look
   alike is not the same as wrong: identical 60 s rows a minute apart are real
   minutes from the old fragmentation bug, not copies.
4. **Name the root cause in one sentence** (which event, which await, which
   field) before writing the fix.

## How a fix gets tested

- **Test first, and watch it fail.** Write the regression test against the
  pure module, run it, see it fail for the reason you expect, then fix.
- **Name the test after the real incident.** Comment it with what happened
  ("Chicago P.D S9E16–18 entered on 15 Nov and again on the 17th"), as the
  existing tests do.
- **Logic goes in a pure, dependency-free file** with a Node test:
  `rules.js`, `session-rules.js`, `series-rules.js`, `list-rules.js`,
  `caption-rules.js`, `youtube-todo-rules.js`. `background.js`, `popup.js`
  and `dashboard.js` only wire it up.
- **Replay the fix over all live sessions** before shipping anything that
  classifies, counts or deletes. Report what it changes ("flags exactly the
  114 rows removed by hand, nothing else"; "removes 309 min of wrongly-English
  time"). A rule that would also hit real data needs a different threshold.
- **When a constant changes, re-check tests that still pass.** A test can keep
  passing while no longer testing anything (the "in-progress today" test after
  the allowance went 2 → 3).
- **Run the suite the way the hooks do:**
  `node --test extension/test/*.test.js` (a bare directory fails on this Node
  version) and `python3 anki-addon/test_push.py`.
- **Say what wasn't verified.** Tests passing is not "works in Chrome". If the
  popup or dashboard wasn't exercised, say so.

## Rules by kind of mistake

### 1. Races: two things changing the same data at once
Session sets saved twice milliseconds apart, quick ticks erasing each other,
a stale lookup overwriting a newer one, two Anki machines lowering each
other's daily total.

- Any read → await → write on shared state (`chrome.storage.local`,
  `kv_state`, a Supabase row) must be serialized. In the worker, session
  state goes through `withSessionLock`; `kv_state` goes through the per-key
  queue in `kvUpdate`.
- Async lookups carry a sequence number and drop superseded answers.
- Two machines writing the same row must merge safely (only raise a total,
  never lower it), never last-write-wins.
- Every event can arrive twice or out of order: a tick before its session
  exists, a finalize from two triggers. Writes must be safe to repeat.

### 2. Background noise treated as real activity
A paused second tab, a throttled background heartbeat, a metadata frame, a
DOM that briefly fails to parse: each once chopped one watch into a row per
minute or kept a session open forever.

- Only a *playing* heartbeat with *counted seconds* may start, end or extend
  a session. Not-playing and zero-second beats change nothing.
- An unreadable value (`null` episode) is not evidence of a change.
- State is per tab (`seriesByTab`), never one global slot several tabs write.
- Re-injected scripts tear down the previous instance; never stack copies.

### 3. Deleting or rewriting data from an incomplete view
Watch ticks pruned on page load by a copy with different keys (204 lost),
migrated keys read before the migration ran, a duplicate cleanup that
quietly cut the goal streak from 109 to 99.

- Destructive work runs only where the deletion it follows actually
  happened (`removeSession`), never on load or from a derived set.
- Migrations run before anything reads the migrated state.
- **Changing live data (any DELETE/PATCH in Supabase, or rewriting
  `kv_state`):** list the rows, compute what changes (daily totals, goal
  streak on every language filter, todo ticks), back the rows up to the
  scratchpad, and **wait for an explicit OK**, even when the request was
  "remove the duplicates". Then delete, and re-query to confirm.

### 4. Silent loss: failures that look like success
Supabase returning only 1000 of 2288 rows, a failed lookup stored as 0 (so it
was never retried), short sessions dropped under the minimum length, sync
errors swallowed, the free egress quota used up by polling.

- Distinguish "unknown" from "zero": a failed request stores `null`, never 0.
- Any floor, cap or filter that discards data must be justified in a comment
  and checked against real rows it would discard.
- Errors reach the user (status text, notification, console with a prefix),
  never a silent catch-and-continue that loses a row. A failed insert goes to
  `pendingRows`.
- Polling costs egress: hidden tabs poll nothing; visible ones ask only for
  what's new.

### 5. Trusting outside data at face value
YouTube's auto-captions mislabelling the spoken language, TMDB's first search
hit being a film, a video's title used as its identity, streaming sites
moving domains.

- Treat YouTube, TMDB and site DOMs as evidence, not truth. Prefer the most
  direct field (audio-track id over caption pairing; `number_of_episodes > 1`
  over search rank).
- Identify things by their stable id (`video_id`), never by a display title.
- A user pin (channel, series) sits above any automatic guess.

### 6. Two copies of the same thing drifting apart
Manifest vs self-heal injecting different script lists, `dashboard.js` vs
`list-rules.js` formatting durations differently, popup stats missing series
time that the status line showed, two laptops on different versions.

- Before changing logic, grep for every copy and every path that does the
  same job (`manifest.json` + `healYouTubeTab`; `dashboard.js` +
  `list-rules.js`; popup + dashboard stats). Change all of them, or say which
  one you left and why.
- Assume the other laptop runs the previous version until it reloads. A
  change to keys or stored formats must work while old and new code coexist.
- `config.local.js` exists on one machine and not the other; nothing may
  require it.

### 7. Rules too strict, or edge cases missed
Zero YouTube on a travel day cost a 72-day streak over a 3m40s clip; August
ended a streak on a day 6 seconds short; a goal increase would have broken
old days; a 01:30 finish was dated the wrong day; the same episode entered
by hand twice.

- Days run 4am → 4am (`logicalNow`/`todayKey`), everywhere: stats, labels,
  "today".
- Rule changes never apply retroactively unless asked (goal history in
  `STREAK_GOAL_HISTORY`).
- Before shipping a streak or goal rule, compute the streak on every language
  filter with the old and new rule over live data, and report the
  difference.
- Hand entry is where duplicates come from: check for an existing row before
  inserting, and let the user override for a real rewatch.

## Shipping

- Ask before committing and pushing, every time.
- Commit messages: one plain sentence for the subject; the body tells the
  incident (what was seen, the root cause, what changed) like the existing
  history.
- After any extension change, remind the user to pull and reload the
  extension in `chrome://extensions` on **both** laptops. Old code keeps
  running until then.
