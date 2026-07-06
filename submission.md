# AI Usage

I used GitHub Copilot to help inspect the Flask route-to-service flow, identify likely root causes, draft regression tests, and refine the documentation for each bug fix. I verified each change by running targeted pytest checks and recorded the results in the root cause analysis entries below.

# Codebase Map for Mixtape

## Main files and what each one does

- `app.py`
  - Defines the Flask application factory `create_app()`.
  - Configures SQLAlchemy and app settings.
  - Registers the main route blueprints from `routes/`.
  - Creates database tables inside the app context when the app starts.
  - Runs the app directly when executed as a script.

- `models.py`
  - Defines all SQLAlchemy models and association tables.
  - Contains entity definitions for `User`, `Song`, `Tag`, `Playlist`, `ListeningEvent`, `Rating`, and `Notification`.
  - Defines many-to-many join tables: `friendships`, `song_tags`, and `playlist_entries`.
  - Provides `to_dict()` helpers for JSON serialization.

- `routes/`
  - `routes/songs.py` — song search, song detail, rating, and listening event endpoints.
  - `routes/playlists.py` — playlist creation, playlist retrieval, playlist song listing, and add-song-to-playlist endpoints.
  - `routes/users.py` — user profile, streaks, notifications, and notification read endpoints.
  - `routes/feed.py` — feed endpoints for friends listening now and user activity.
  - Each route module imports service functions and returns JSON responses.

- `services/`
  - `services/search_service.py` — handles song search and retrieving songs by ID.
  - `services/playlist_service.py` — creates playlists, retrieves playlist metadata, and lists playlist songs.
  - `services/streak_service.py` — records listening events and updates user streaks.
  - `services/notification_service.py` — creates notifications, adds songs to playlists with notification logic, rates songs, and retrieves notifications.
  - `services/feed_service.py` — builds feed responses for listening-now and activity.
  - Services contain business logic and data access separate from HTTP request parsing.

- `seed_data.py`
  - Populates a local database with test data for users, songs, playlists, tags, listening events, and notifications.
  - Useful for development and manual testing.

- `tests/`
  - Unit tests for playlist logic, search logic, and streak logic.
  - Each test file configures an in-memory SQLite database, seeds data, and verifies service behavior.

- `requirements.txt`
  - Lists Python dependencies required to run the app.

- `README.md`
  - Provides setup instructions, app structure, and commands to run the app and tests.

## Feature data flow example: adding a song to a playlist and generating a notification

1. A client sends a request to the playlist route:
   - `POST /playlists/<playlist_id>/songs`
   - JSON body includes `song_id` and `added_by`.

2. `routes/playlists.py` handles the incoming request:
   - reads `song_id` and `added_by` from `request.get_json()`.
   - validates required values.
   - calls `add_to_playlist(playlist_id, song_id, added_by)` from `services.notification_service`.

3. `services/notification_service.add_to_playlist()` executes business logic:
   - loads the `Song`, `User`, and `Playlist` records from the database using `db.session.get()`.
   - raises `ValueError` if any resource is missing.
   - appends the song to the playlist by updating the playlist relationship.
   - commits the database transaction.
   - if the person who added the song is not the original sharer, it creates a `Notification` record.

4. The route returns a success response:
   - `201 Created` with `{ "message": "Song added to playlist" }`.

5. Later, `GET /users/<user_id>/notifications` can return that notification:
   - `services.notification_service.get_notifications()` loads notifications for the user and returns JSON-ready dictionaries.

## Patterns in app organization

- **Separation of concerns**
  - `routes/` only handles HTTP request/response behavior.
  - `services/` contains business rules and database interactions.
  - `models.py` defines the schema and serialization helpers.

- **Blueprint-based routing**
  - Each domain area has its own blueprint: `songs`, `playlists`, `users`, and `feed`.
  - This keeps endpoint organization modular and easy to extend.

- **Database-first design**
  - Models are central, and service functions use them directly.
  - Most route responses are built from model `to_dict()` output.

- **Explicit error handling**
  - Services raise `ValueError` for missing resources.
  - Routes catch those errors and convert them to `404` or `400` responses.

- **JSON API style**
  - All routes return JSON responses with consistent keys like `error`, `message`, `count`, and entity objects.

- **Feature-focused services**
  - Each service file maps to a clear feature area: search, playlists, streaks, notifications, and feeds.
  - This makes it easier to locate the logic behind a given endpoint.

## Notes on route behavior

- `routes/feed.py` uses only `GET` methods because no `methods` argument is declared.
- `routes/songs.py` supports both `GET` and `POST` for read vs. state-changing actions.
- `routes/playlists.py` separates playlist creation (`POST /playlists/`) from playlist reading (`GET /playlists/<playlist_id>`).
- `routes/users.py` includes both read-only endpoints and one state-changing endpoint to mark notifications as read.

## Summary

This app is structured as a clean Flask API with:
- one app factory in `app.py`
- models in `models.py`
- service logic in `services/`
- HTTP routing in `routes/`
- seeded development data in `seed_data.py`
- targeted unit tests in `tests/`

The main pattern is clear separation between request handling (`routes`) and business/data logic (`services`), with models providing the shared data schema and serialization.

## Root Cause Analysis

### Issue 3: The same song keeps showing up twice in search

- How I reproduced it:
  - I ran the existing search tests and then exercised the search flow with a song that had multiple tags.
  - A query matching that song returned the same song multiple times in the response.

- How I found the root cause:
  - I followed the request path from the route in `routes/songs.py` to the service in `services/search_service.py`.
  - The route calls `search_songs(query)` and returns the service output as JSON.

- Precise root cause:
  - The SQL query in `services/search_service.py` joined songs to `song_tags` and returned all matching rows.
  - Because the join created one row per tag association, a single song with multiple tags appeared once per matching tag row.
  - In other words, the query was not de-duplicating the song rows before returning results.

- Fix:
  - I updated the query to add `.distinct()` so each matching song is returned once, even when it has several tags.
  - I also added a regression test in `tests/test_search.py` to ensure a song with multiple tags only appears once in search results.

- Side-effect check:
  - I reran `pytest -q tests/test_search.py` after the change.
  - Result: 6 passed in 0.63s.

### Issue 2: Friends Listening Now shows people from yesterday

- How I reproduced it:
  - I traced the feed endpoint through the route and into the feed service, then inspected the query used for “Friends Listening Now”.
  - The service was returning older listening events without applying a freshness cutoff.

- How I found the root cause:
  - I followed the request path from the feed route in `routes/feed.py` to `services/feed_service.py`.
  - The route calls `get_friends_listening_now(user_id)`, which builds the response from listening events.

- Precise root cause:
  - The service was not filtering listening events by a recent-time threshold before returning results.
  - As a result, older events from previous days could still appear in the “Friends Listening Now” list.

- Fix:
  - I added a recency cutoff using `RECENT_THRESHOLD = timedelta(minutes=30)` and filtered events with `ListeningEvent.listened_at >= cutoff`.
  - I also preserved the per-friend deduplication so the UI shows one recent entry per friend.

- Side-effect check:
  - I reviewed the updated service logic and confirmed it now restricts the feed to recent activity only.

### Issue 4: I got notified when a friend added my song to a playlist but not when they rated it

- How I reproduced it:
  - I followed the rating flow from `routes/songs.py` into `services/notification_service.py`.
  - When a user rated a song that another user had shared, no notification was created for the sharer.

- How I found the root cause:
  - I inspected the `rate_song()` service function and compared it with the playlist-notification path in `add_to_playlist()`.
  - The rating path saved the rating but never called the notification creation logic.

- Precise root cause:
  - The `rate_song()` function updated or created the `Rating` record and committed it, but it did not notify the song’s original sharer after the rating was saved.

- Fix:
  - I updated `rate_song()` to create a `song_rated` notification whenever a user rates a song they did not share.
  - I also added a regression test in `tests/test_notifications.py` to ensure the sharer receives the notification.

- Side-effect check:
  - I reran `pytest -q tests/test_notifications.py` after the change.
  - Result: 1 passed in 0.50s.
