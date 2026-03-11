# ⏰ Zoho Projects → Zoho Creator Scheduled Auto-Sync

A production-tested Deluge scheduler script that **automatically syncs the latest projects** from **Zoho Projects** into **Zoho Creator** on a recurring schedule — keeping your Creator records always up to date without manual intervention.

> ✅ **Live tested:** 50 projects processed | 50 updated | 0 errors

---

## 📋 Table of Contents

- [Overview](#overview)
- [How It Works](#how-it-works)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Configuration](#configuration)
- [Placeholders Reference](#placeholders-reference)
- [Field Mapping](#field-mapping)
- [Lookup Logic](#lookup-logic)
- [Logging Guide](#logging-guide)
- [Scheduler Setup](#scheduler-setup)
- [Important Notes](#important-notes)
- [Related Scripts](#related-scripts)
- [Changelog](#changelog)
- [Author](#author)

---

## Overview

This script runs as a **Zoho Creator Scheduled Function** and fetches the latest 50 projects from Zoho Projects, then upserts them into a Creator form — updating existing records and creating new ones automatically.

It is the **companion script** to the [bulk sync script](../zoho-projects-bulk-sync-to-creator) which handles the one-time historical migration. This scheduler keeps things in sync going forward.

---

## How It Works

```
[Zoho Projects API]
        ↓  GET /projects?index=1&range=50
[Fetch 50 latest projects]
        ↓
[Extract standard + custom fields from cfMap]
        ↓
[Resolve linked records]
   Client  → 3-attempt fuzzy lookup → auto-create if missing
   Engine  → 2-attempt fuzzy lookup → skip if missing (Books workflow)
   Location → 2-attempt fuzzy lookup → skip if missing
        ↓
[Check if project exists in Creator by Project_Id]
   EXISTS  → updateRecord on Projects report
   NEW     → createRecord on Projects form
        ↓
[Log results with emoji indicators]
```

---

## Features

- ✅ **Scheduled execution** — runs automatically, no manual triggering needed
- ✅ **Upsert logic** — updates existing records, creates new ones
- ✅ **3-attempt fuzzy client lookup** — exact → contains → startsWith
- ✅ **Auto-creates missing clients** in Creator
- ✅ **Safe `subString()` call** — length-guarded (prevents index-out-of-bounds on short names)
- ✅ **Custom field extraction** via `cfMap` loop
- ✅ **HTML tag stripping** on rich text fields
- ✅ **Date format conversion** — `MM-dd-yyyy` → `dd-MMM-yyyy`
- ✅ **Emoji log output** — easy to scan results at a glance
- ✅ **Zero errors** in production with 50 projects per run

---

## Prerequisites

| Requirement | Details |
|---|---|
| Zoho Creator App | Your Creator application |
| OAuth Connection (Projects) | Named `YOUR_PROJECTS_CONNECTION` |
| OAuth Connection (Creator) | Named `YOUR_CREATOR_CONNECTION` |
| Creator Reports | Contacts report, Engines report, Locations report, Projects report |
| Creator Forms | Contacts form, Projects form |
| Zoho Projects Portal ID | Your numeric portal ID |

---

## Configuration

Replace all `YOUR_*` placeholders in the script before using. See the [Placeholders Reference](#placeholders-reference) table below.

```deluge
portalId = "YOUR_PORTAL_ID";
```

That's the only value you need to change to control which portal is synced.

To adjust **how many projects** to fetch per scheduler run, change `range=50`:

```deluge
projects_url = "https://projectsapi.zoho.com/restapi/portal/" + portalId + "/projects/?index=1&range=50";
```

> ⚠️ Keep `range` at 50 or below to stay within Zoho's API rate limit of 100 requests per 2 minutes, since each project triggers multiple Creator API calls (lookups + upsert).

---

## Placeholders Reference

Replace every placeholder in the script with your actual values:

| Placeholder | What to Replace With |
|---|---|
| `YOUR_PORTAL_ID` | Your Zoho Projects numeric portal ID |
| `YOUR_PROJECTS_CONNECTION` | Your Zoho Projects OAuth connection name in Creator |
| `YOUR_CREATOR_CONNECTION` | Your Zoho Creator OAuth connection name |
| `YOUR_APP_NAME` | Your Zoho Creator app link name (e.g. `myapp`) |
| `YOUR_PROJECT_NAME` | Your Zoho Creator project link name (e.g. `project-management`) |
| `YOUR_CONTACTS_REPORT` | Creator report name for contacts/clients |
| `YOUR_CONTACTS_FORM` | Creator form name to create new contacts |
| `YOUR_ENGINES_REPORT` | Creator report name for engines |
| `YOUR_LOCATIONS_REPORT` | Creator report name for locations |
| `YOUR_PROJECTS_REPORT` | Creator report name for projects (used for update lookup) |
| `YOUR_PROJECTS_FORM` | Creator form name to create new projects |

---

## Field Mapping

### Standard Fields (Zoho Projects API → Creator)

| Creator Field | Projects API Key |
|---|---|
| `Project_Name` | `name` |
| `Project_Id` | `id_string` |
| `Status` | `custom_status_name` |
| `Start_Date` | `start_date` (converted) |
| `End_Date` | `end_date` (converted) |
| `Owner` | `owner_name` |
| `Owner_Email` | `owner_email` |

### Custom Fields (`cfMap` → Creator)

| Creator Field | Projects Custom Field Key |
|---|---|
| `Test_Type` | `Test Type` (HTML stripped) |
| `Invoice_Status1` | `Invoice Status` |
| `Total_Invoice_amount` | `Sale Order Total` |
| `Invoiced_date` | `Invoiced Date` (converted) |
| `Client` (lookup) | `Customer` |
| `Engine` (lookup) | `Engine Name` |
| `Location` (lookup) | `Location Name` |

> Adjust the custom field keys in `cfMap.get("...")` to match your actual Zoho Projects custom field display names.

---

## Lookup Logic

### Client (3 attempts + auto-create)
```
1. Exact:      Name == "customer_name"
2. Contains:   Name contains "customer_name"
3. StartsWith: Name starts with first N chars  ← length-guarded
→ Not found:   Auto-create in Contacts form
```

### Engine (2 attempts, no auto-create)
```
1. Exact:    Engines_Name == "engine_name"
2. Contains: Engines_Name contains "engine_name"
→ Not found: Log ⚠️ warning and skip (managed by Books workflow)
```

### Location (2 attempts, no auto-create)
```
1. Exact:    Location_Name == "location_name"
2. Contains: Location_Name contains "location_name"
→ Not found: Log ⚠️ warning and skip
```

> `⚠️ Engine not found` and `⚠️ Location not found` warnings are **expected and normal** — they do not prevent the project record from being updated successfully.

---

## Logging Guide

```
=== SCHEDULER RUN STARTED === Projects fetched: 50
✅ UPDATED [id] Project Name | Client: ... | Invoice: ... | Amount: ...
🆕 CREATED [id] Project Name | Client: ... | Invoice: ... | Amount: ...
⚠️ Engine not found (skipping): Engine Name
⚠️ Location not found (skipping): Location Name
🆕 CLIENT CREATED: New Client Name
❌ UPDATE ERROR [id] Project Name | {error response}
❌ CREATE ERROR [id] Project Name | {error response}
=== SCHEDULER RUN COMPLETE ===
Processed: 50
Success: 50 (Updates: 48 | Creates: 2)
Skipped: 0
Errors: 0
```

| Emoji | Meaning |
|---|---|
| ✅ | Record successfully updated |
| 🆕 | Record or client successfully created |
| ⚠️ | Lookup warning — Engine or Location not found (non-blocking) |
| ❌ | API error on create or update |
| ℹ️ | Fuzzy match fallback used (contains or startsWith) |

---

## Scheduler Setup

1. Open **Zoho Creator** → Your App → **Settings** → **Schedulers**
2. Click **New Scheduler**
3. Select this function
4. Set your preferred frequency:

| Frequency | Use Case |
|---|---|
| Every 1 hour | High-activity portals |
| Every 6 hours | Medium-activity portals |
| Daily | Low-activity portals |

5. Save and enable the scheduler

---

## Important Notes

- The Zoho Projects REST API does **not** support `sort_column` or `sort_order` query parameters for the GET projects endpoint — using them causes the API to return zero results silently. This script uses the plain endpoint without sort params.
- API rate limit: **100 requests per 2 minutes**. With 50 projects and ~5 API calls per project, you use ~250 calls per run — stay within limits by keeping `range=50` or lower.
- This script always fetches `index=1` (the first page). If you need to sync older projects, use the [bulk sync script](../zoho-projects-bulk-sync-to-creator) instead.

---

## Related Scripts

- 🔄 [zoho-projects-bulk-sync-to-creator](../zoho-projects-bulk-sync-to-creator) — One-time bulk migration of 8,500+ historical projects (paginated, page-by-page)

---

## Changelog

### [1.0.0] — 2026-03-12
- Initial production release
- Tested live: 50 projects | 50 success | 0 errors
- Fixed: Removed unsupported `sort_column` and `sort_order` params from Projects API URL (caused silent zero-result response)
- Fixed: Safe `subString(0, N)` with length guard in Client startsWith lookup
- All client-specific values replaced with generic `YOUR_*` placeholders for public release

---

## Author

**Rafiullah Nikzad**
Senior Zoho Developer — Zoho Authorized Partner

- 🌐 Portfolio: [rafiullahnikzad.netlify.app](https://rafiullahnikzad.netlify.app)
- 💻 GitHub: [github.com/rafiullahnikzad](https://github.com/rafiullahnikzad)
- 💼 LinkedIn: [Zoho Afghanistan Community](https://www.linkedin.com/in/rafiullahnikzad)

---

## License

MIT License — free to use, modify, and distribute with attribution.
