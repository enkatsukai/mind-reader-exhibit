# Can the Machine Read Your Mind?

An offline autocomplete exhibit built as a single HTML file. Open `index.html` in a modern browser; no installation or network connection is needed.

## Play

Choose categories and play five rounds. Suggestions use a prefix-based frequency model. Learned phrases, visitor scores, and settings stay in the current browser's local storage.

## Add phrase data

In Settings, use **Add data to a category** to merge JSON phrase counts into an existing category. It accepts a phrase-count object, a list of phrases, or a nested category object. Phrases are limited to 40 characters and five words; counts are rounded to whole numbers.

## Live Stats

View accuracy charts, category results, and the leaderboard. CSV and model JSON exports are available from the dashboard. Demo visitors are kept separate from real visitor stats and exports.

## Move saved play data

In Settings, download a full backup on the device that has your saved play data. On the other device, open the app, choose that backup, and confirm restore. A backup contains the learned model, visitor names and scores, round history, settings, and demo charts. Keep it private. Restoring replaces the current browser data.

Backups are manual snapshots; this offline app does not sync automatically to GitHub.

To clear local data, use the confirmed reset controls in Settings. Browser local storage does not sync across devices.


## Data library

- `data/mind-reader-current-dataset.json` is the current phrase model for loading in Settings.
- `data/steam_games.json` contains the Steam game phrases used as source data.
- `data/mind-reader-full-backup.json` is an anonymized sample full backup with visitor history, settings, demo charts, and the learned model. It is included for restore-format testing; real backups may contain names and should remain private.

The latest polished exhibition build is `index_final_version.html`. It keeps the game offline and adds the refined landing screen, clearer learning charts, and multi-category JSON import.
