# G Yoder Audio Expressions client dashboard

A single-page tracker for wedding DJ clients: inquiry, quote, deposit, Google Calendar, planning file, playlists, balance, thank-you email and photos.

`index.html` is the whole app. It runs as a private Claude artifact, which gives it saved data (`db`) and access to Google Calendar and Google Drive (`mcp`). Opened anywhere else, it loads but has no data.

- Client records and email templates live in the artifact's database, not in this repository. Keep client details out of commits.
- Pushing here does not update the live page. It has to be republished separately.
- Email opens as a draft in Yahoo Mail. The app never sends anything.

## Capabilities the page needs

- `db`: read and write limited to `admin`
- Google Calendar: `list_events`, `create_event`, `update_event`
- Google Drive: `search_files`, `create_file`, `share_file`

## Test

With Playwright and Chromium installed, run `node test/smoke.js`. It uses made-up clients and a stand-in for Google, and prints what happened at each step. The last line should be `errors []`.
