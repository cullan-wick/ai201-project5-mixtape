# Mixtape Bug Hunt — Submission

Branch: `bugfix/mixtape` — one commit per fix.
Bugs fixed: **#1 (streaks), #2 (listening now), #3 (search duplicates)**.

---

## AI Usage

I used Claude Code throughout this project, and verified everything it told me
against the actual code and by running it myself.

- **Codebase orientation:** I asked it to summarize each file in `services/`
  and `routes/` and to trace call chains (e.g., "trace what happens when a user
  rates a song, starting from the route"). This is how I built the codebase map
  below before opening any bug.
- **Debugging:** For each bug I asked it to explain the suspicious function I
  had already located and to name edge cases (e.g., "what does
  `datetime.weekday()` return for Sunday?" and "what does an outer join to an
  association table do to the row count?"). It also wrote small reproduction
  scripts that I ran against the seeded database and the test suite.
- **Where I had to verify / where AI was incomplete:** The biggest example was
  Bug #3. The issue description and the test docstrings say a 3-tag song comes
  back 3 times, but when we actually ran the tests and the live search, there
  were **no visible duplicates** — the defective join was there, but SQLAlchemy's
  legacy `Query.all()` deduplicates identical mapped entities in the installed
  version (2.0.51), masking the bug in Python. I only trusted the diagnosis
  after comparing the raw SQL row count (3 rows) against the entity count
  (1) with `session.execute(query.statement)`. This was a good reminder that
  reading code and pattern-matching isn't enough — you have to run it. Details
  in the Bug #3 entry.
- I reviewed every fix and every explanation in this document myself; the RCA
  conclusions are ones I confirmed by executing the code, not just by asking.

---

## Codebase Map

*(Written before starting any bug work.)*

### Main files and their roles

- **`app.py`** — Flask app factory (`create_app`) and SQLAlchemy setup. Accepts
  a test config override, which is how the tests swap in an in-memory SQLite DB.
- **`models.py`** — All 7 SQLAlchemy models: `User`, `Tag`, `Song`,
  `ListeningEvent`, `Rating`, `Playlist`, `Notification`, plus three
  association tables:
  - `friendships` — symmetric user↔user many-to-many (seed data inserts both
    directions explicitly).
  - `song_tags` — song↔tag many-to-many. `Song.tags` loads via
    `lazy="subquery"`, and `Song.to_dict()` inlines tag names — important for
    Bug #3, because search does **not** need a join to return tags.
  - `playlist_entries` — playlist↔song join table with extra columns
    (`position`, `added_by`, `added_at`); song order is explicit, not
    insertion order.
  - Streak state lives directly on `User` (`listening_streak`,
    `last_listened_at`) — there's no separate streak table.
- **`routes/`** — Thin HTTP layer: each route parses input, calls exactly one
  service function, and formats the JSON response. No business logic here.
  - `songs.py` — search, song detail, rate, listen.
  - `playlists.py` — create playlist, get songs, add song.
  - `users.py` — profile, streak, notifications.
  - `feed.py` — listening-now and activity feeds.
- **`services/`** — All business logic. One service per feature area:
  `streak_service`, `feed_service`, `search_service`, `notification_service`,
  `playlist_service`. Every open issue maps to exactly one service file.
- **`seed_data.py`** — Drops and recreates the DB with 5 users, 13 songs
  (deliberately 0 / 1 / 3+ tags), 3 playlists, and listening events at
  specific ages. Its comments encode *intended* behavior (e.g., "Recent events
  (within the past 30 minutes) — should appear in 'listening now'"), which
  turned out to be the spec for Bug #2.
- **`tests/`** — pytest suites for streaks, search, and playlists, using an
  in-memory SQLite DB. Several tests encode the expected (fixed) behavior and
  fail against the buggy code.

### Data flow: a user listens to a song (streak update)

`POST /songs/<song_id>/listen` → `routes/songs.py:listen()` extracts
`user_id` from the JSON body → `streak_service.record_listening_event(user_id,
song_id)` loads the `User`, creates a `ListeningEvent` stamped
`datetime.now(timezone.utc)`, then calls `update_listening_streak(user, now)`,
which compares `now.date()` to `user.last_listened_at.date()`:

- no prior listen → streak = 1
- same day → no change
- exactly 1 day later → streak += 1
- anything else → streak resets to 1

and finally updates `user.last_listened_at` and commits. The same
`ListeningEvent` rows created here are what `feed_service` queries for the
"Friends Listening Now" feed — one write path feeding two features.

### Data flow: adding a song to a playlist triggers a notification

`POST /playlists/<id>/songs` → `routes/playlists.py:add_song()` →
`notification_service.add_to_playlist()` validates song/user/playlist, appends
the song to `playlist.songs`, and — if the adder isn't the original sharer —
calls `create_notification()` for `song.shared_by`. (By contrast,
`rate_song()` in the same file saves the `Rating` but never calls
`create_notification()` — that asymmetry is Issue #4.)

### Patterns noticed

- Strict route → service layering; services own the `db.session.commit()`.
- All timestamps are UTC; `update_listening_streak` defensively re-attaches
  `tzinfo` because SQLite returns naive datetimes.
- Every `to_dict()` lives on the model, so services return plain dicts and
  routes just `jsonify` them.
- The seed data and test docstrings openly describe the intended behavior for
  each buggy area — they're effectively the specification.

---

## Bug #1 — My listening streak keeps resetting

**Fix commit:** `fix: remove weekday condition that reset streaks on Sundays`

### How I reproduced it

The bug needs three conditions at once: the user has listened before
(`last_listened_at` set, skipping the first-listen branch), the previous
listen was exactly one calendar day earlier (`days_since_last == 1`), and
today is a Sunday. The existing test
`tests/test_streaks.py::test_streak_increments_on_sunday` encodes exactly this:
`update_listening_streak(u, saturday)` with 2024-06-15 12:00 UTC, then
`update_listening_streak(u, sunday)` with 2024-06-16 12:00 UTC.

Running `python -m pytest tests/test_streaks.py -v` before any change:

```
FAILED tests/test_streaks.py::test_streak_increments_on_sunday - assert 1 == 2
1 failed, 4 passed
```

After the Saturday call the streak is 1 as expected; after the Sunday call it
is 1 instead of 2 — reset instead of incremented. The other four streak tests
pass, isolating the failure to the Saturday→Sunday transition and matching the
reported "keeps resetting" symptom (it fires every single week).

### How I found the root cause

The README maps the issue to `services/streak_service.py`. I traced the call
chain from `POST /songs/<id>/listen` in `routes/songs.py` →
`record_listening_event()` → `update_listening_streak()`. The function is
short, and the docstring lists four streak rules — none of which mention
weekdays. So the `and today.weekday() != 6` clause on the consecutive-day
branch (line 73) immediately stood out as a condition with no corresponding
rule. I confirmed with a quick check that `datetime.weekday()` returns 6 for
Sunday (Monday = 0), so the clause specifically excludes Sundays — exactly the
condition the failing test exercises. That one-to-one match between the extra
clause and the failing scenario is what made me confident this was the cause,
not just a suspicious area.

### The root cause

In `update_listening_streak()`:

```python
elif days_since_last == 1 and today.weekday() != 6:
    user.listening_streak += 1
else:
    user.listening_streak = 1
```

`datetime.weekday()` returns 6 for Sunday. So when a user listens on a Sunday
exactly one day after their last listen — a genuine consecutive day — the
`elif` fails on the second clause and control falls into the `else`, which
resets the streak to 1. Every streak that spans a Saturday→Sunday boundary is
destroyed, which is every streak longer than a week — hence "keeps resetting."

### My fix and side-effect check

Removed the weekday clause so the branch is just `elif days_since_last == 1:`.
That is the smallest change that makes the code match the documented rules:
the day-difference math alone decides increment vs. reset, on every day of the
week.

Side-effect check: all 5 streak tests pass, covering both sides of every
boundary — first listen (streak = 1), same-day repeat (no change),
consecutive day including Saturday→Sunday (increment), and a skipped day
(reset). I also confirmed `GET /users/<id>/streak` still returns correctly via
a test-client smoke test. Nothing else in the codebase reads `weekday()`.

---

## Bug #2 — Friends Listening Now shows people from yesterday

**Fix commit:** `fix: tighten listening-now window from 24 hours to 30 minutes`

### How I reproduced it

Data condition: a friend whose most recent `ListeningEvent` is hours old — the
state any real user is in once their friends stop listening. Freshly seeded
data masks this (all three of nova's friends get events 10–20 minutes old, and
the feed dedupes to the most recent event per friend), so I simulated time
passing by shifting every `ListeningEvent.listened_at` back 5 hours in a
`flask shell`-style script, then called
`get_friends_listening_now(nova.id)`:

```
listening-now feed for nova (nobody has listened in the last 5 hours):
  darius - Midnight Drive - listened 5.17 hours ago
  simone - Still Waters  - listened 5.26 hours ago
  kenji  - First Light   - listened 5.34 hours ago
```

Friends who hadn't listened in over 5 hours were still presented as
"listening now" — and anything up to 24 hours old would be too, matching the
"people from yesterday" report. (An earlier accidental repro: my DB had been
seeded days before, and the feed showed *nothing* — consistent with a 24-hour
cutoff rather than a "now" cutoff.)

### How I found the root cause

README maps the issue to `services/feed_service.py`. Reading top-down:
`GET /feed/<user_id>/listening-now` → `get_friends_listening_now()`, which
filters `ListeningEvent.listened_at >= cutoff` with
`cutoff = now - RECENT_THRESHOLD`. The query, ordering, and per-friend
dedup logic are all correct — the only lever controlling staleness is the
module constant `RECENT_THRESHOLD = timedelta(hours=24)`. What made me
confident about both the cause *and* the intended value was the seed data:
`seed_data.py` explicitly comments "Recent events (within the past 30 minutes)
— should appear in 'listening now'" and creates a second batch starting at 2
hours old labeled "should NOT appear in 'listening now' after fix". The
intended window sits between 30 minutes and 2 hours; 30 minutes is the value
the seed authors name.

### The root cause

`RECENT_THRESHOLD` was `timedelta(hours=24)`. The filter
`listened_at >= datetime.now(utc) - RECENT_THRESHOLD` therefore admitted any
event from the past full day into a feed whose whole meaning is "listening
*now*". Nothing was wrong with the comparison or the timezone handling — the
window itself was 48× too wide for the feature's semantics.

### My fix and side-effect check

Changed the constant to `timedelta(minutes=30)`, the value the seed data
documents as intended. One line; the query logic is untouched.

Side-effect check, both sides of the boundary: on a fresh seed, the feed still
shows all three friends (events 10–20 minutes old — inside the window); after
shifting events 5 hours back, the feed is empty. `get_activity_feed()` — the
other function in the file, documented as deliberately *not* recency-filtered —
still returns all 8 historical events, confirming it doesn't share the
constant. The full test suite result is unchanged, and
`GET /feed/<id>/listening-now` returns correctly via a test-client smoke test.

---

## Bug #3 — The same song keeps showing up twice in search

**Fix commit:** `fix: drop tag join that duplicated multi-tag songs in search results`

### How I reproduced it

The condition that triggers the duplicate is a song with **two or more tags**
matching the search — for the seeded `Crown Heights Anthem` (3 tags), the
search SQL yields the song 3 times; 0- and 1-tag songs appear once, which is
why users saw the duplication as inconsistent.

Reproducing honestly required going below the Python surface. The provided
test `test_search_no_duplicates_multi_tag_song` (docstring: "bug causes it to
be 3") actually **passes** on this environment, and hitting
`/songs/search?q=Crown` against the seeded DB returned 1 result. So I compared
the raw SQL result against what the ORM hands back:

```python
q = (db.session.query(Song)
     .outerjoin(song_tags, Song.id == song_tags.c.song_id)
     .filter(db.or_(Song.title.ilike('%Crown%'), Song.artist.ilike('%Crown%'))))
print(len(db.session.execute(q.statement).all()))  # -> 3 rows
print(len(q.all()))                                # -> 1 entity
```

The query genuinely produces 3 duplicate rows; the installed SQLAlchemy
(2.0.51) masks it because the legacy `Query.all()` API deduplicates identical
mapped entities in Python. Any environment or refactor that executes the same
statement 2.0-style (`session.execute(select(...))`), or an older/newer ORM
without that legacy behavior, returns the song 3 times — which is the behavior
the issue, the test docstrings, and the seed comments all describe.

### How I found the root cause

README maps the issue to `services/search_service.py`. `GET /songs/search` →
`search_songs()`, which is a single query: `query(Song)` + an
`outerjoin(song_tags)` + an `ilike` filter on title/artist. Two things stood
out on reading: (1) the join brings in one row per matching `(song, tag)` pair
— standard SQL fan-out — and (2) **nothing in the query uses the joined
table**: no tag column is selected, filtered, or ordered on. Tags reach the
response through `Song.to_dict()`, which reads the `Song.tags` relationship
(`lazy="subquery"` in `models.py`), completely independent of this query. The
moment of confidence was the 3-rows-vs-1-entity comparison above: it proved
the fan-out exists at the SQL level and that the join is its only source,
while also explaining why my initial repro attempt showed nothing.

### The root cause

`search_songs()` outer-joined `Song` to the `song_tags` association table for
no reason — presumably a leftover from an attempt to load or filter by tags.
A join multiplies each song row by the number of matching association rows, so
a song with N ≥ 2 tags comes back N times, a 1-tag song once, and a 0-tag
song once (outer join keeps it). The result set was then returned as-is (no
`DISTINCT`, no dedup), producing duplicate entries exactly for multi-tag
songs. On this exact SQLAlchemy version the legacy Query API happened to hide
the duplicates in Python, but the defect — a row-multiplying join that serves
no purpose — is in the query itself.

### My fix and side-effect check

Removed the `outerjoin(song_tags, ...)` line (and the now-unused `song_tags`
import). Filtering is only on `Song.title` / `Song.artist`, so the query needs
no join at all; this fixes the root cause (row fan-out) rather than papering
over it with `DISTINCT`, and works regardless of ORM dedup behavior.

Side-effect check: the raw SQL row count for the 3-tag song is now 1
(previously 3). Tags still appear in results —
`search_songs('Crown')` returns
`[('Crown Heights Anthem', ['rap', 'hip-hop', 'boom bap'])]` — because
`to_dict()` loads them via the relationship, not the removed join. All 5
search tests pass (match found, no duplicates for 0/1/3-tag songs, empty
result for no match), the rest of the suite is unchanged, and
`GET /songs/search?q=Crown` returns `count: 1` via a test-client smoke test.

---

## Final verification

- `pytest tests/` → **11 passed, 2 failed** — the 2 remaining failures are
  `tests/test_playlists.py`, which cover Issue #5 (not attempted).
  All streak and search tests pass.
- Smoke test against the seeded app: `/songs/search?q=Crown` → 1 result,
  `/feed/<nova>/listening-now` → 3 fresh friends (0 stale ones after aging
  events), `/users/<nova>/streak` → 200.
- `git log --oneline` on `bugfix/mixtape` shows one `fix:` commit per bug
  (screenshot submitted separately).
