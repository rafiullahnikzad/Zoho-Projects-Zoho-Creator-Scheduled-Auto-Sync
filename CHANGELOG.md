# Changelog

All notable changes to this project are documented in this file.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [1.0.0] — 2026-03-12

### Added
- Initial production release of `scheduler_sync_projects_to_creator`
- Fetches latest 50 projects from Zoho Projects REST API (`index=1&range=50`)
- Full `cfMap` extraction loop for Projects custom fields
- Date format conversion: `MM-dd-yyyy` → `dd-MMM-yyyy` for `Start_Date`, `End_Date`, `Invoiced_date`
- HTML tag stripping on `Test_Type` field (`<div>`, `</div>`, `<br>`, `<br/>`)
- **Client lookup** with 3-attempt fuzzy matching (exact → contains → startsWith)
- **Auto-create client** in Contacts form when no match found
- **Engine lookup** with 2-attempt matching (exact → contains); no auto-create
- **Location lookup** with 2-attempt matching (exact → contains); no auto-create
- **Upsert logic**: checks Projects report by `Project_Id`
  - Existing record → `updateRecord`
  - New record → `createRecord`
- Per-run counters: `success_count`, `update_count`, `create_count`, `skip_count`, `error_count`
- Emoji log indicators: ✅ 🆕 ⚠️ ❌ ℹ️
- Summary block at end of each execution

### Fixed
- Removed unsupported `sort_column=created_date&sort_order=desc` params from the API URL — these caused the Zoho Projects REST API to silently return zero results
- Safe `subString(0, N)` with length guard in Client Attempt 3 to prevent index-out-of-bounds runtime error on short client names

### Security
- All client-specific values (portal ID, app names, connection names, report names) replaced with `YOUR_*` placeholders for safe public release

---

## Roadmap

- [ ] Add configurable `range` parameter via a Creator settings record (avoid hardcoding)
- [ ] Add execution log form in Creator to track each scheduler run with timestamp and counts
- [ ] Add error notification email when `error_count > 0`
- [ ] Support syncing projects modified after a stored `last_sync_date` instead of always fetching index=1
