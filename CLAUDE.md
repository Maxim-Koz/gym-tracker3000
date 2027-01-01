# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Reptr is a Flutter workout tracker (weight/reps, rest-pause and drop sets, body weight, progress graphs), backed by Supabase and usable offline. The app is branded "Reptr" (Android application ID `com.maxim.reptr`), but the Dart package is `gym_tracker`. It is distributed through closed testing on Google Play.

## Commands

```bash
flutter pub get
flutter run
flutter analyze
flutter test
flutter test test/stats_service_test.dart                # one file
flutter test test/widget_test.dart --plain-name "calendar shows month title"   # one test
flutter build appbundle                                  # release; signing needs android/key.properties (untracked)
dart run flutter_launcher_icons                          # after changing assets/icon/icon.png
dart run flutter_native_splash:create
```

The app version (`version:` in `pubspec.yaml`) supplies the Android versionName/versionCode.

## Architecture

There is no repository or state-management layer: screens are `StatefulWidget`s that call the `DBHelper()` singleton directly and pass rows around as `Map<String, dynamic>`. `provider` is used only for `ThemeProvider`. Routes are named and registered in `lib/main.dart`, with parameters passed through route `arguments`.

### Offline-first data layer

Several files in `lib/services/` cooperate here:

- `db_helper.dart` is the only data API screens should use. It picks between Supabase and the cache for each call.
- `local_cache_db.dart` is the sqflite cache (`gym_tracker_cache.db`) plus the `pending_operations` queue. Everything is scoped by `user_id`.
- `sync_service.dart` calls `syncPendingOperations()` then `warmCaches()` when connectivity returns, and every 2 minutes.
- `network_preferences.dart` holds the per-user mobile data setting. If it is off, a mobile-only connection counts as offline.

How it behaves:

- **Reads** of lists return the cache immediately when it is non-empty and refresh it in the background, so a caller does not see the refreshed rows until it reads again.
- **Writes** go to Supabase first. Only errors matched by `_looksOffline` fall back to the cache and queue; others are rethrown.
- **Temp IDs**: rows created offline get a negative ID and `pending = 1`. On sync, `replace*Id` swaps in the real ID and cascades it to cached child rows. Writes whose parent has a temp ID are always queued, even when online.
- **The queue stores only `op_type` and `local_id`**. Sync reads the row's current cached values, so editing a row that is still waiting to be inserted needs only a cache update. Operations replay in order, and the first failure stops the run and leaves the rest queued.
- **Refreshes** replace only `pending = 0` rows, so unsynced edits must be marked pending to survive. Deletes of synced rows made offline are soft (`deleted = 1`) until synced.
- **`upsert*` methods replace the whole row**. Omitted optional arguments reset to their defaults, so pass every existing field (e.g. `includeBodyweight`).

Adding a persisted column means changing the Supabase table, `onCreate`, a new `onUpgrade` step (use `_ensureColumn` and bump `version`), the cache upsert/refresh/decode methods, and the insert/update and `_sync*` methods in `DBHelper`.

### Data model

Supabase tables are `profiles`, `exercises`, `sessions`, `sets` and `body_weights`. `supabase/migrations/` contains only the `delete_my_account` RPC; the table schema is not in this repo. A new user-owned table also needs to be covered by that RPC.

Some data is encoded in non-obvious places:

- `exercises.data` (JSON) holds `groups` (group membership) and `metadata` (the exercise's free-form note). Preserve unknown keys when updating it.
- Group names (including empty groups) and ordering are stored only in SharedPreferences, keyed by user ID (`exercise_grouping.dart`), so they do not sync between devices.
- One-rep-max and "ignore in graph" are markers inside `sessions.note` (`[orm]`, `[ignore_graph]`). Use the `session_note_utils.dart` helpers to write notes, and strip the markers before display.
- Rest-pause sets are child `sets` rows linked by `parent_set_id`; drop sets share a `group_index`.
- Negative weights are valid (assisted exercises); only reps must be positive.
- `include_bodyweight` belongs to the exercise. The column of the same name on sessions is a leftover.

Use `formatWeight` when filling weight edit fields, since other rounding would lose precision on save.

### Sessions and accounts

- `InstallSessionGuard` signs out a session restored by the OS after a reinstall, and runs before `SyncService` starts.
- Password reset uses the deep link `com.maxim.reptr://reset-callback/`; the `passwordRecovery` auth event in `main.dart` opens `/reset_password`.
- Logout and account deletion (`settings_screen.dart`) each clear the local cache and per-user preferences. New per-user local state must be cleared in both.
- `DataMigrationService` and `LegacyLocalDb` import data from the old SQLite-only version of the app, tracked by `profiles.local_data_migrated`.

## Tests

Tests run without initialising Supabase. Code that they reach must tolerate `Supabase.instance` throwing, as `_currentScope()` in `network_preferences.dart` does; the preference and grouping helpers take a `userIdOverride` for this purpose. There are no tests for `DBHelper`, `LocalCacheDb` or sync.
