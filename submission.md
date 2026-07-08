# Mixtape Bug Hunt — Submission

## AI Usage

I used Claude Code throughout this project as a pair for reading and navigating
the codebase, not for guessing fixes blind:

- **Codebase orientation (Milestone 1):** Had it read every file in `app.py`,
  `models.py`, `routes/`, and `services/` and summarize each file's
  responsibility, then trace the full rate-a-song call chain
  (`routes/songs.py` → `notification_service.rate_song()`). This is reflected
  in the "Codebase Map" section below.
- **Reproduction (Milestone 2):** Rather than asking the AI to guess where bugs
  were, it wrote small reproduction scripts that called the actual service
  functions directly (in a Flask app context against the seeded DB) and printed
  actual vs. expected behavior for all 5 filed issues, before any fix code was
  written.
- **Where AI output was wrong and had to be corrected by actually running code:**
  My first hypothesis for Issue #3 (search duplicates) — a missing `.distinct()`
  after the `song_tags` outer join — looked right by inspection, matching the
  obvious SQL-level cause. But running the reproduction against the real,
  seeded DB showed 0 duplicates, not 3. Rather than accepting the code-reading
  guess, we ran the raw SQL directly (which confirmed 3 duplicate rows) and
  then the exact same query through the modern `select()`/`scalars()` API
  (which also reproduced 3 duplicates) to isolate the discrepancy: SQLAlchemy's
  legacy `Query.all()` API (what `search_service.py` actually uses)
  auto-deduplicates full-entity results by primary key, silently masking the
  bug on the installed `SQLAlchemy==2.0.51`. This is documented in the
  "Milestone 2" section below and is a good example of why the reproduce-first
  discipline matters — an AI-plausible root cause wasn't actually the observed
  bug, and only running the code (not just reading it) caught that.
- **Fix verification:** Every fix was re-run through the same reproduction
  script used to confirm the bug, plus `pytest tests/`, before committing —
  the AI's claim that a fix "should work" was checked against actual output
  each time, not taken on faith (e.g. the Issue #2 fix initially looked like it
  hadn't worked in a naive test, until we noticed the seeded data gave the test
  friend an unrelated recent event that was masking the result — caught by
  inspecting the actual returned data, not by re-asking the model).

## Codebase Map

### App structure

- **`app.py`** — Flask app factory (`create_app`). Configures SQLAlchemy (SQLite by
  default), registers four blueprints under URL prefixes (`/songs`, `/playlists`,
  `/users`, `/feed`), and calls `db.create_all()` at startup. Exposes the shared `db`
  instance that every model and service imports.
- **`models.py`** — Defines 6 SQLAlchemy models: `User`, `Song`, `ListeningEvent`,
  `Rating`, `Playlist`, `Notification`, plus three association tables:
  - `friendships` — symmetric many-to-many between users.
  - `song_tags` — many-to-many between songs and tags.
  - `playlist_entries` — many-to-many between playlists and songs, but it's *not* a
    plain join table: it carries `position` (explicit ordering), `added_by`, and
    `added_at`. Songs in a playlist have an explicit position, not just insertion
    order — `get_playlist_songs` relies on sorting by this column.
  - `Rating` has a unique constraint on `(user_id, song_id)` — a user can only have
    one rating per song; rating again updates the existing row rather than creating
    a duplicate.
- **`routes/`** — one blueprint per resource. Every route handler does request
  parsing/validation, delegates to a `services/` function, and formats the response
  (via each model's `to_dict()`). No business logic lives in routes.
  - `songs.py` — search, get song detail, rate a song, log a listen.
  - `playlists.py` — create playlist, get playlist detail, list/add songs.
  - `users.py` — user profile, streak, notifications (list + mark read).
  - `feed.py` — friends' "listening now" and general activity feed.
- **`services/`** — where all business logic and DB queries live; this is also
  where all 5 reported bugs live, per the README.
  - `streak_service.py` — `record_listening_event()` logs a `ListeningEvent` and
    calls `update_listening_streak()`, which compares `now.date()` to
    `user.last_listened_at.date()` to decide whether to increment (consecutive day),
    reset (gap), or no-op (same day).
  - `feed_service.py` — `get_friends_listening_now()` returns each friend's most
    recent `ListeningEvent` within a rolling 24-hour window; `get_activity_feed()`
    is the unfiltered version (most recent N events, any age).
  - `search_service.py` — `search_songs()` does a case-insensitive `ilike` match on
    title/artist, outer-joined to `song_tags` to pull in tags.
  - `notification_service.py` — `create_notification()` is the generic
    write path. `add_to_playlist()` adds a song to a playlist and then calls
    `create_notification()` to tell the original sharer. `rate_song()` saves/updates
    a `Rating` row. `get_notifications()` / `mark_as_read()` read/update
    notifications.
  - `playlist_service.py` — `create_playlist()`, `get_playlist()`,
    `get_playlist_songs()` (joins `playlist_entries` and orders by `position`),
    `get_user_playlists()`.
- **`tests/`** — `test_streaks.py`, `test_search.py`, `test_playlists.py` exercise
  the corresponding services.
- **`seed_data.py`** — populates the DB with 5 users, 13 songs, 3 playlists, 10 tags
  for local testing.

### Data flow: rating a song and notifying the sharer

`POST /songs/<song_id>/rate`
→ `routes/songs.py:rate()` parses `user_id`/`score` from the JSON body
→ calls `notification_service.rate_song(user_id, song_id, score)`
→ `rate_song()` validates the score range, looks up the `Song` and rater `User`,
  checks for an existing `Rating` (via the unique `user_id, song_id` constraint) to
  decide insert vs. update, commits, and returns the `Rating`.

Note the naming: `rate_song` lives in `notification_service.py`, not
`streak_service` or a dedicated ratings module — the file is really "things that
can produce a notification," which is why `add_to_playlist` (which *does* call
`create_notification()`) lives right next to it. By contrast, `rate_song` itself
never calls `create_notification()` — it only writes the `Rating` row. This
asymmetry between the two "friend interacts with your shared song" flows
(playlist-add notifies, rating doesn't) is directly relevant to Issue #4.

### Patterns noticed

- **Routes are thin.** Every blueprint handler's job is: parse request → call one
  service function → `jsonify()` the result (using each model's `to_dict()`) →
  translate `ValueError` into a 4xx JSON error. All logic and all DB queries live in
  `services/`.
- **Services take/return primitives or model instances, not `Flask` objects.**
  Read functions (`get_song`, `get_playlist`, `get_notifications`) return plain
  dicts/lists; write functions (`rate_song`, `record_listening_event`,
  `create_playlist`) return the SQLAlchemy model instance and let the route call
  `.to_dict()`.
- **Validation via `ValueError`.** Services raise `ValueError` for "not found" or
  bad-input cases; routes uniformly catch `ValueError` and turn it into a 400/404
  JSON response. There's no custom exception hierarchy.
- **Ordering/state is often modeled via extra columns on association tables**
  (`playlist_entries.position`, `.added_by`, `.added_at`) rather than separate
  entities — worth checking closely whenever a bug involves ordering or "most
  recent" semantics (playlists, feed).
- **Time-based logic uses `datetime.now(timezone.utc)` consistently**, and several
  services do their own date/window math directly (`streak_service` comparing
  `.date()`, `feed_service` using a `timedelta(hours=24)` cutoff) rather than
  relying on a shared utility — so each is a separate place a boundary condition
  bug can hide.

## Milestone 2 — Reproduction Notes

Reproduced each issue directly against the service layer (Flask app context on the
seeded DB), the same functions the routes call, and confirmed the actual API
endpoints via `curl` where relevant. No fix code has been written yet.

- **Issue #1 (streak resets on Sunday) — reproduced.** Set a user's
  `last_listened_at` to a Saturday, then called
  `streak_service.update_listening_streak(user, <that Sunday>)` (one calendar day
  later, i.e. a legitimate consecutive-day listen). Expected streak 12 → 13;
  actual streak reset to 1. Root cause is visibly the `today.weekday() != 6` guard
  in `update_listening_streak` — it special-cases Sundays and refuses to
  increment.

- **Issue #2 (Friends Listening Now shows yesterday's activity) — reproduced.**
  Inserted a `ListeningEvent` for a friend timestamped 22 hours in the past (i.e.
  "last night" relative to "this morning"), then called
  `feed_service.get_friends_listening_now()`. The friend still appeared. Root
  cause: `RECENT_THRESHOLD = timedelta(hours=24)` is a rolling 24-hour window, not
  a "today" (calendar-day) boundary, so anything from up to 24h ago still counts
  as "now."

- **Issue #3 (duplicate search results) — attempted, could not reproduce.**
  Searched `"Anthem"` (matches "Crown Heights Anthem", which has 3 tags) via both
  `search_service.search_songs()` directly and the live `GET /songs/search`
  endpoint. Both returned exactly 1 result, not 3. Investigated further: raw SQL
  against `song LEFT OUTER JOIN song_tags` genuinely returns 3 duplicate rows (the
  join fans out once per tag, and `search_service.py` never calls `.distinct()` —
  that part of my original hypothesis is a real latent code smell). But
  `db.session.query(Song)...all()` (SQLAlchemy's legacy `Query` API, which is what
  `search_service.py` uses) automatically de-duplicates full-entity results by
  primary key — confirmed by installed `SQLAlchemy==2.0.51` in this environment
  (`requirements.txt` only pins `sqlalchemy>=2.0.0`). Swapping to the modern
  `select()`/`session.execute().scalars()` API on the exact same join *does*
  reproduce 3 duplicates, confirming the join is the mechanism, but the code as
  actually written doesn't surface it as user-visible duplicates on this
  dependency version. Per the milestone guidance, setting this one aside in favor
  of a bug I can actually observe end-to-end; may revisit as a stretch (the
  missing `.distinct()` is still worth hardening even if currently masked).

- **Issue #4 (no notification on rating) — reproduced.** Had one user rate
  another user's shared song via `notification_service.rate_song()`, then checked
  `get_notifications()` for the sharer — count was unchanged. Root cause: unlike
  `add_to_playlist()`, which explicitly calls `create_notification()` after
  recording the playlist change, `rate_song()` only writes the `Rating` row and
  never calls `create_notification()` at all.

- **Issue #5 (last song in a playlist never shows up) — reproduced.** Added a new
  song to a playlist's join table directly (see incidental finding below for why
  not via the API), then called `playlist_service.get_playlist_songs()`. The
  newly-added (highest-position) song was missing from the result; the playlist
  reported one fewer song than it actually contained. Root cause:
  `get_playlist_songs()` returns `songs[:-1]` instead of `songs` — an off-by-one
  slice that unconditionally drops the last item after sorting by position.

### Incidental finding (not one of the 5 tracked issues)

While reproducing Issue #5 through the real `POST /playlists/<id>/songs` endpoint,
the request failed with a 500 error:
`sqlite3.IntegrityError: NOT NULL constraint failed: playlist_entries.position`.
`notification_service.add_to_playlist()` adds a song via
`playlist.songs.append(song)`, which is a plain SQLAlchemy many-to-many
relationship — it only populates the `playlist_id`/`song_id` columns on the
`playlist_entries` association table, not the required `position` and `added_by`
columns (both `nullable=False`, no default). In practice this means **adding a
song to a playlist through the actual API currently always fails**, independent
of the `[:-1]` bug. I worked around it for reproduction by inserting into
`playlist_entries` directly, the same way `seed_data.py` and `tests/test_playlists.py`
do. This is a real, user-facing bug (every "add song to playlist" request 500s)
but sits outside the 5 filed issues — flagging it here in case it's worth fixing
alongside Issue #5 for a truly working playlist-add flow.

## Milestone 3 — Root Cause Analysis

### Issue #1 — My listening streak keeps resetting

**How I reproduced it:** Set a user's `last_listened_at` to a Saturday, then
called `streak_service.update_listening_streak(user, <the following Sunday>)` —
a genuinely consecutive calendar day. Streak went from 12 to 1 instead of 13.

**How I found the root cause:** The bug is filed against `streak_service.py`
(per the README), so I read `update_listening_streak()` top to bottom, since
it's the only function that mutates `listening_streak`. The three-way
`if/elif/else` on `days_since_last` was the obvious place to look, and the
`elif` branch immediately stood out for having a second condition ANDed in
(`and today.weekday() != 6`) that has nothing to do with "was this a
consecutive day" — that's the only thing in the function that treats one day
of the week differently from the rest.

**The root cause:** `update_listening_streak()` only increments the streak
when `days_since_last == 1` *and* `today.weekday() != 6`. Python's
`date.weekday()` returns `6` for Sunday, so this condition is false — and the
streak falls through to the `else` branch and resets to 1 — every time a
user's consecutive-day listen happens to land on a Sunday. There's no
legitimate reason a consecutive-day check should exclude one specific weekday;
this reads as leftover/incorrect logic, not an intentional rule.

**My fix and side-effect check:** Removed the `and today.weekday() != 6`
clause so the `elif` is simply `days_since_last == 1`
(`services/streak_service.py`). Re-ran the reproduction: Sat → Sun now
correctly goes 12 → 13. Checked the other two branches are untouched: same-day
listens still no-op (`days_since_last == 0`), and real gaps (`days_since_last
>= 2`, any weekday) still reset to 1. `pytest tests/` (13 tests, none of which
cover streaks directly but exercise search/playlists) still passes with no
regressions.

### Issue #4 — I got notified when a friend added my song to a playlist but not when they rated it

**How I reproduced it:** Called `notification_service.rate_song(rater_id,
song_id, 5)` for a song shared by a different user, then checked
`get_notifications()` for the sharer before and after. The count was
unchanged — no notification was created, matching the report exactly (rating
saves, but silently, with no notification).

**How I found the root cause:** Followed the call chain named in the README:
`POST /songs/<song_id>/rate` → `routes/songs.py:rate()` →
`notification_service.rate_song()`. Reading `rate_song()` end to end, it
validates the score, loads the `Song`/`User`, upserts the `Rating` row, and
commits — and then returns. Nothing in it calls `create_notification()`.
Comparing it against `add_to_playlist()` right above it in the same file made
the gap obvious: `add_to_playlist()` does the equivalent write *and then*
checks `if song.shared_by != added_by_user_id` and calls
`create_notification()`. `rate_song()` has no equivalent block at all.

**The root cause:** `notification_service.py` has two "a friend interacted
with your shared song" flows — adding to a playlist and rating — but only one
of them (`add_to_playlist`) was ever wired up to actually call
`create_notification()`. `rate_song()` persists the `Rating` but never
notifies the song's original sharer, so ratings are silently invisible to the
person who shared the song, regardless of who rates it or how many times.

**My fix and side-effect check:** After the existing commit in `rate_song()`,
added the same shape of check `add_to_playlist()` uses — `if song.shared_by !=
user_id: create_notification(...)` — with a `"song_rated"` notification type
and a body describing who rated the song and the score
(`services/notification_service.py`). Re-ran the reproduction: notification
count now goes from 1 to 2 after a friend rates a shared song. Verified the
existing behaviors still work: rating your own song still doesn't self-notify
(same guard as playlist-add), re-rating an already-rated song still updates
the existing `Rating` row rather than duplicating it (untouched
existing/upsert logic), and `add_to_playlist()`'s own notification path is
unmodified. `pytest tests/` still passes.

### Issue #5 — The last song in a playlist never shows up

**How I reproduced it:** Inserted a new song directly into a playlist's
`playlist_entries` join table at the next `position` (bypassing the
incidental `add_to_playlist()` 500 noted above — see that section), then
called `playlist_service.get_playlist_songs()`. The playlist actually
contained 7 songs but the function returned 6; the newest song was always the
one missing.

**How I found the root cause:** The README maps Issue #5 to
`playlist_service.py`, and the darius report says "the missing one is always
whatever was added most recently," which points at ordering/position logic
specifically rather than a filter condition. `get_playlist_songs()` queries
`Song` joined to `playlist_entries`, orders by `position` ascending, and then
returns `[song.to_dict() for song in songs[:-1]]`. The `[:-1]` slice on an
otherwise-correct, fully-fetched, correctly-ordered list is the whole bug —
`tests/test_playlists.py` even has a comment on the affected assertion
("Bug causes this to return 4") confirming this is the intended fault.

**The root cause:** After building the full, correctly-ordered list of songs
in the playlist, `get_playlist_songs()` slices it with `songs[:-1]`, which
unconditionally drops the last element. Since the list is sorted ascending by
`position`, the last element is always the most-recently-added song — so the
function always hides exactly one song, and it's always the newest one,
matching the report precisely.

**My fix and side-effect check:** Changed `songs[:-1]` to `songs`
(`services/playlist_service.py`) — the query already does all the necessary
filtering and ordering; there was never a reason to drop the tail element.
Re-ran the reproduction: a 7-song playlist now returns all 7, including the
just-added song. Checked the two adjacent existing tests
(`test_playlist_returns_songs_in_order`, `test_empty_playlist_returns_empty_list`)
still pass — ordering logic and empty-playlist handling were untouched by this
change. Full `pytest tests/` suite (13 tests) passes.

## Stretch — Issue #2 (4th bug fixed)

### Issue #2 — Friends Listening Now shows people from yesterday

**How I reproduced it:** Removed a friend's other listening events (seed data
otherwise gives every one of nova's friends a very recent event, which was
masking the bug on my first attempt), then added one `ListeningEvent` for that
friend timestamped 22 hours in the past — i.e. genuinely "last night" relative
to "this morning." `feed_service.get_friends_listening_now()` still returned
that friend as currently listening.

**How I found the root cause:** README maps this to `feed_service.py`. The
docstring for `get_friends_listening_now()` says it should show friends who
"listened to something recently... today," and the code computes `cutoff =
datetime.now(timezone.utc) - RECENT_THRESHOLD` with `RECENT_THRESHOLD =
timedelta(hours=24)`. That's a rolling 24-hour window, which is a different
thing from "today" — an event from 11pm last night is only ~10 hours old at
9am, well inside a 24-hour rolling window, even though it's not from today by
the calendar.

**The root cause:** The feed's recency filter is implemented as "within the
last 24 hours" rather than "since midnight, local/UTC today." Those two
definitions agree for roughly half of any given day and diverge for the other
half — any event from the previous evening stays inside the 24-hour window
until the same clock time rolls around the next day, which is exactly the
"hangs around until the same time the next day" behavior nova reported.

**My fix and side-effect check:** Replaced the rolling `timedelta(hours=24)`
cutoff with a calendar-day boundary: `cutoff =
datetime.combine(now.date(), time.min, tzinfo=timezone.utc)` — midnight UTC of
the current day (`services/feed_service.py`; removed the now-unused
`RECENT_THRESHOLD` constant and `timedelta` import). Re-ran the reproduction:
the 22-hours-ago ("last night") event is now correctly excluded. Verified a
genuinely same-day event (30 minutes ago) still appears, so the fix narrows
the window without breaking the "currently listening" use case. Confirmed
`get_activity_feed()` (the unfiltered activity feed, deliberately not
time-boxed) is untouched. `pytest tests/` still passes.
