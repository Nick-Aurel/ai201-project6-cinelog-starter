# PR Response Doc — CineLog Watchlist Feature

## AI Usage
Used AI (Cursor) as a pair-programming partner throughout:

1. **Codebase orientation:** Asked for summaries of `models.py`, `collection_service.py`, and `test_collection.py` before addressing review comments — especially how `add_to_collection()` deduplicates and what the nonexistent-film test expects — then verified those summaries against the actual source.
2. **Workflow / git recovery:** Used AI to diagnose why `feature/watchlist` was missing after forking with “Copy the main branch only,” and to walk through fetching `upstream` and rebasing onto the UUID `main`.
3. **Design stress-test (Comments 4 & 5):** After drafting visibility and sort-order positions grounded in CineLog being a community app and in `get_collection()`’s recency sort, asked what a careful reviewer might push back on (privacy default; alphabetical browse for large lists). Kept the same positions but explicitly acknowledged those tradeoffs in the written responses — the final arguments are ours, not a generic AI essay.
4. **Commit hygiene check:** Gave the final `git log --oneline` to confirm conventional prefixes and one-logical-change-per-commit before screenshotting.

## Comment 1 — Rename
**What I did:**
Renamed `save_to_watchlist()` to `add_to_watchlist()` in `services/watchlist_service.py` to match CineLog's `verb_to_noun` convention (same pattern as `add_to_collection()`). Updated the import and call site in `routes/watchlist/watchlist.py`.

**How I verified:**
Ran a project-wide search for `save_to_watchlist` — zero remaining matches. Confirmed the only call site was the watchlist route's POST handler. `pytest tests/ -v` passed after the rename.

## Comment 2 — Deduplication
**What I did:**
Added an `AlreadyInWatchlistError` exception and a pre-insert lookup in `add_to_watchlist()`, mirroring `add_to_collection()`: after confirming the film exists, query `WatchlistEntry` by `(user_id, film_id)` and raise if a row already exists; otherwise create the entry.

**How I verified:**
Compared the new check line-for-line against `add_to_collection()` in `services/collection_service.py` (same `filter_by` → `.first()` → raise pattern). Full suite `pytest tests/ -v` still passed.

## Comment 3 — Missing test
**What I did:**
Created `tests/test_watchlist.py` with `test_add_to_watchlist_nonexistent_film_raises`, modeled on `test_add_to_collection_nonexistent_film_raises` in `tests/test_collection.py` — same app/user fixtures, `pytest.raises(FilmNotFoundError)`, and assertion that a missing `film_id` fails cleanly. Uses a nonexistent UUID (`00000000-0000-0000-0000-000000000000`), matching the collection test after the film-ID UUID refactor.

**How I verified:**
`pytest tests/test_watchlist.py -v` passed, then `pytest tests/ -v` (5 passed).

## Comment 4 — Default visibility
**My position:**
Keep `public=True` as the default for new `WatchlistEntry` rows.

**Reasoning:**
CineLog is framed as a *community* film tracking app (README: users log films, rate them, and build collections shared in a social context). Watchlists are discovery surfaces — “what are you planning to watch?” — not a private diary. Matching that product intent, a new entry should be visible to others unless the user opts out later. Starting public also matches how users already treat collections: the platform’s primary lists are meant to be browsed, not siloed. Leaving the boolean on the model (`WatchlistEntry.public`) still allows a private path without inventing a second feature; we just choose the community-friendly default for the first write.

**Tradeoff acknowledged:**
Defaulting to public can surprise privacy-conscious users who assumed “my list” meant private, and it can leak titles someone would rather keep offline (e.g. unreleased screeners, spoilers). The cost of that tradeoff is real if we never expose a toggle. I’m accepting that for v1 because CineLog’s differentiation is social discovery; the right follow-up is an explicit `public` parameter on add (or a settings default), not flipping the global default to private and making the community empty by default.

## Comment 5 — Sort order
**My position:**
Agree with the reviewer — sort watchlists by `date_added` descending (newest first), not alphabetically. I updated `get_watchlist()` accordingly.

**Reasoning:**
A watchlist behaves more like a queue than a catalog index. Users add films as they hear about them and come back asking “what did I just save?” or “what’s next on the stack?” Recency answers that without forcing a mental title search. It also keeps list endpoints consistent: `get_collection()` already returns `date_added` descending, so watchlist and collection read the same mental model for “what changed recently on my lists.”

**Engagement with reviewer's point:**
You argued that most users want to see what they added recently — I agree, and that’s the behavior I shipped. Alphabetical still helps when a list is long and the user knows the exact title, but that’s a search/filter problem, not the default sort for a “saved for later” queue. If we need browse-by-title later, we can add an optional `sort=` query param; the default should stay recency so the empty-query experience matches how people use a watchlist day to day.

## Comment 6 — Rebase
**What conflicted:**
Rebased `feature/watchlist` onto `upstream/main` (`git fetch upstream && git rebase upstream/main`). Two UUID-related issues surfaced:

1. **`.gitignore` (add/add):** `main` already had a `.gitignore` (from the merged chore PR), so our earlier `chore: add .gitignore` commit conflicted. I skipped that commit with `git rebase --skip` and kept `main`'s version (includes `.pytest_cache/`).
2. **Film ID type / missing model:** After rebase, `models.py` came from `main` (UUID `Film.id`) and no longer included `WatchlistEntry` — that class had lived on the pre-refactor branch base, not in a commit that re-applied cleanly. Watchlist service/route docs still described integer `film_id`s, and the watchlist test used a fake integer id.

**How I resolved it:**
Re-added `WatchlistEntry` to `models.py` with `film_id` as `db.String(36)` FK to `film.id` (UUID), matching `CollectionEntry`. Updated `add_to_watchlist` / route docs to describe UUID `film_id`, and aligned the nonexistent-film test with the collection UUID sentinel.

**How I verified no conflict remains:**
`git status` clean of conflict markers; `git log --merges upstream/main..HEAD` shows no merge commits; linear history confirmed with `git log --oneline upstream/main..HEAD`. `pytest tests/ -v` passes after the UUID model restore.

## Commit history screenshot

![git log --oneline on feature/watchlist](docs/gitlog-screenshot.png)



## Stretch Features

### `remove_from_watchlist()`
Added `remove_from_watchlist(user_id, film_id)` and `NotInWatchlistError` in `services/watchlist_service.py`, mirroring `remove_from_collection()`. Wired `DELETE /watchlist/<user_id>/remove` the same way as the collection remove route. Covered by `test_remove_from_watchlist_removes_entry`.

### Second edge-case test
Added `test_remove_from_watchlist_missing_raises` — removing a film that was never on the list. Chose this case because it locks in the failure path reviewers care about for destructive ops (don’t silently succeed / don’t 500), and it parallels `NotInCollectionError` in the collection suite. Also added `test_add_to_watchlist_duplicate_raises` and `test_add_to_watchlist_respects_public_false` to cover dedup and the visibility toggle.

### Visibility toggle (`public` on add)
`add_to_watchlist()` now accepts `public=True` by default. `POST /watchlist/<user_id>/add` passes through an optional JSON `public` field (`data.get("public", True)`), so callers can create a private entry without changing the community default. This addresses the Comment 4 tradeoff in a concrete API way while keeping `public=True` as the default.

## PR Description

### What this feature does
Adds a watchlist to CineLog so users can save films they want to watch later (separate from collection / already-watched). Exposes `GET /watchlist/<user_id>`, `POST /watchlist/<user_id>/add` (optional `public` body field), and `DELETE /watchlist/<user_id>/remove`, with service-layer validation for missing films, duplicate entries, and missing removals — following the same patterns as the collection feature.

### Design decisions
1. **Default visibility:** New watchlist entries default to `public=True` so the feature matches CineLog’s community / discovery product direction; privacy remains available via the `public` field for a later explicit toggle.
2. **Sort order:** `get_watchlist()` sorts by `date_added` descending (newest first), matching `get_collection()` and treating the watchlist as a recency queue rather than an alphabetical catalog.

### How to manually test
1. Activate the venv, install deps if needed, start the app: `python app.py`
2. Ensure a user and film exist (via existing film/collection seed/API or by inserting rows in the SQLite DB).
3. Add a film to a watchlist:
   ```bash
   curl -s -X POST "http://127.0.0.1:5000/watchlist/<user_id>/add" \
     -H "Content-Type: application/json" \
     -d '{"film_id":"<film_uuid>"}'
   ```
   Expect `201` and a JSON body with the new entry.
4. Fetch the list:
   ```bash
   curl -s "http://127.0.0.1:5000/watchlist/<user_id>"
   ```
   Expect the film present; after adding a second film, the most recently added should appear first.
5. Duplicate add: repeat step 3 with the same `film_id` — expect `409` / `AlreadyInWatchlistError`.
6. Missing film: POST a random UUID — expect `404` / `FilmNotFoundError`.
7. Private add (stretch):
   ```bash
   curl -s -X POST "http://127.0.0.1:5000/watchlist/<user_id>/add" \
     -H "Content-Type: application/json" \
     -d '{"film_id":"<another_film_uuid>","public":false}'
   ```
   Expect `201` with `"public": false`.
8. Remove (stretch):
   ```bash
   curl -s -X DELETE "http://127.0.0.1:5000/watchlist/<user_id>/remove" \
     -H "Content-Type: application/json" \
     -d '{"film_id":"<film_uuid>"}'
   ```
   Expect `200`; GET should no longer list that film.
9. Run the automated suite: `pytest tests/ -v` (collection + watchlist tests should pass).
