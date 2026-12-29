---
name: eclective-data
description: >-
  Query Eclective Hospitality's weekly venue reporting data (revenue,
  covers, budgets, KPIs, labour, COGS, reviews, email/web marketing,
  delivery, booking heatmaps), coordinate Mystery Diner visits, and administer
  dashboard users and roles (superadmin) through the `eclective` MCP server.
  Use whenever the user asks about venue performance, a weekly report,
  portfolio/group totals, ad-hoc SQL, diner applications and approvals, matching,
  visit scheduling, briefings, reminders, report publication, or managing
  dashboard users, roles, invitations, and venue access.
---

# Eclective reporting data

The **`eclective`** MCP server provides venue-scoped reporting reads and
superadmin-only Mystery Diner and user/role administration operations. Coordinator
and account tools can create or edit assignments, manage user roles and venue
access, send invitations or recovery emails, and send push notifications.
Use them only within the user's requested scope. Reporting SQL remains read-only;
never use SQL to bypass the coordinator or admin endpoints or their role checks.

If connecting to MCP fails with **401**, check for a missing, expired or revoked
PAT. The user can mint one at the dashboard **Settings → API tokens** page and export it:
`export ECLECTIVE_PAT=ec_pat_…` (the plugin's MCP config reads that env
var). The secret is shown only once at creation. If reporting works but Mystery
Diner tools return 401/403, the user may lack management access. Replacing the PAT
does not grant a role. The API checks current roles, including additive grants,
on every call. Never request or expose the service API key.

## Conventions — read these before interpreting any number

- **Money is EUR cents.** Divide by 100 for euros. `1234567` = €12,345.67.
- **Percentages are decimals.** `0.15` means 15%. Do not multiply by 100
  at the data boundary — only when displaying.
- **`week_start` is the Monday of an ISO week**, `YYYY-MM-DD`. There is no
  "week number" parameter — resolve to the Monday date first.

## Start reporting work with discovery

1. `list_weeks` → which weeks have data (newest is usually the one to use
   if the user says "last week" / doesn't specify).
2. `list_venues` → the venue **slugs** + names + category + status. All
   per-venue tools take a `slug`, not a display name.

Don't guess a slug or a week — look them up.

## Tools

Structured reads (each maps to a reporting endpoint, already venue-scoped):

| Tool | Returns |
| --- | --- |
| `list_venues()` | venues you can access: slug, name, category, status |
| `list_weeks()` | ISO-Monday `week_start` dates that have data |
| `get_overview(week_start, category?)` | portfolio rollup: per-venue cards + group totals. `category` ∈ premium, casual, bars, qsr, cinema |
| `get_venue_weekly(slug, week_start)` | full weekly report: revenue, covers, budget, KPIs, labour, COGS, briefing |
| `get_venue_daily(slug, week_start)` | per-day revenue + covers |
| `get_venue_reviews(slug, week_start)` | Google + OpenTable review snapshot |
| `get_venue_marketing(slug, week_start)` | Klaviyo email marketing metrics |
| `get_venue_web_analytics(slug, week_start)` | GA4 sessions + booking conversion |
| `get_venue_delivery(slug, week_start)` | Deliveroo + Just Eat channels |
| `get_venue_heatmap(slug, weeks?)` | day-of-week × hour avg covers over the last N weeks (default 13) |

Prefer a structured tool when one fits the question — it's pre-shaped and
cheaper than SQL. Reach for `query_sql` for cross-venue aggregation,
trends, rankings, or anything the structured tools don't cover.

### `query_sql(sql, reason)`

One read-only `SELECT` (or `WITH`/CTE) over the reporting tables. Returns
`{columns, rows, row_count, truncated, elapsed_ms}`. Provide a short
`reason` — it's written to the audit log.

- **One statement only.** No `INSERT/UPDATE/DELETE/DDL`, no
  schema-qualified names, no `set_config`/`current_setting`/`pg_read_file`.
  A `LIMIT` is injected for you; a 15s statement timeout applies.
- Results are **automatically filtered to your permitted venues** by
  Postgres row-level security — you don't (and can't) add a venue filter
  to widen access.
- **Allowlisted tables:** `venues`, `revenue`, `revenue_daily`, `covers`,
  `budgets`, `kpis`, `labour`, `cogs`, `marketing_email`, `marketing_web`,
  `reviews`, `reservations`, `revenue_historical`, `briefings`.

Example — top 5 venues by revenue for a week (remember: cents):

```sql
SELECT v.name, r.revenue_cents
FROM revenue r
JOIN venues v ON v.slug = r.venue_slug
WHERE r.week_start = '2026-05-25'
ORDER BY r.revenue_cents DESC
LIMIT 5
```

When you present figures to the user, convert cents → euros and decimals
→ percent. State the `week_start` you used so they can confirm the period.


## Mystery Diner coordinator

Atlas is the companion frontend for viewing and editing the same saved briefings.
All tools call the same REST API, with the caller's identity and existing
superadmin permissions. No interactive browser session is required for these
calls. In a headless run, use the caller's task and configured tool permissions as
authorization; do not add an approval pause for actions they already requested.
Do not contact diners during an audit or read-only reporting task.

1. `list_open_venues()` to get a schedulable venue slug. This registry includes
   external venues excluded from reporting's `list_venues()`. Never change venue
   eligibility to make an assignment work.
2. `match_diners(venue_slug, visit_date, limit?)` to see ranked eligible diners.
   Explain the reasons for a recommendation. Availability is free text: read it
   before selecting a diner. Do not claim the venue is booked by scheduling it.
3. `get_briefing_defaults(venue_slug, playbook?)` to inspect the default briefing.
   Premium EUR180, casual EUR120, bars EUR80; money arguments are integer cents.
   There is no default booking URL: use a verified URL for the selected venue.
4. `schedule_visit(diner_id, venue_slug, visit_date, client_schedule_id,
   playbook?, briefing_overrides?)` creates the assignment with defaults plus
   supplied overrides. Generate a UUID for `client_schedule_id` and reuse the
   same ID and request on a timeout/retry. A new UUID means a new assignment.
   Scheduling notifies the diner. Return the saved briefing, not a guessed draft.
5. `update_diner_visit(visit_id, briefing_overrides?, visit_date?, status?)`
   merges only supplied briefing fields; null clears a field. The other values
   remain unchanged. Changes may notify the diner. Submitted visits are immutable.

Pool and progress tools:

| Tool | Purpose |
| --- | --- |
| `list_diners(status?)` | Profiles, completeness and active/applicant/inactive status |
| `approve_diner(id)` | Activate an applicant and send the approval email |
| `set_diner_status(id, status)` | Change pool status; use approve_diner for applicant approval |
| `list_visits(week_start?, status?)` | Progress timestamps, briefing and publication; week_start is Monday |
| `get_diner_visit(visit_id)` | Saved assignment and capture evidence |
| `nudge_diner(visit_id)` | State-specific push + email; one per visit/state/day in Dublin time |
| `get_diner_report(visit_id)` | Calculated scores, recorded answers and available AI narrative |
| `unpublish_report(visit_id)` | Remove the report from venue reporting while preserving its evidence |
| `republish_report(visit_id)` | Restore an unpublished submitted report |

A valid submission publishes automatically. `approved_at` indicates publication;
there is no routine report approval gate. The AI summary may arrive later and
never changes scores or publication. Empty narrative does not mean unpublished.
If the user unpublishes a report, retries and later narrative writes must leave
it unpublished. Never invent answers or ratings to make a report look complete.

Nudge responses contain independent push/email statuses. `sent` means accepted
by the provider, not read by the diner. Report `failed`, `skipped`, `no_token`,
`partial` or `pending` honestly. Repeating the same nudge that day returns its
recorded outcomes; do not promise a retry will resend it. There is no scheduler.


## Full Mystery Diner templates

Use the template catalogue for reusable visit setups. Each definition contains
`name`, `description`, `scan` and `briefing_defaults`. The scan covers booking,
capture steps and copy, live prompts, photo requirements, experience questions,
standards categories, scoring weights, rollups and briefing display fields.
Only `briefing_defaults` populates assignments; legacy `scan.briefing.example`
is illustrative. Template writes require Mystery Diner access and send no messages.

1. `list_diner_templates(include_archived?)` discovers the current catalogue.
   Premium, Casual, Bars and QA short are included. Atlas displays the same
   full catalogue at Mystery Diner → Templates.
2. `get_diner_template(slug, revision?)` returns a complete current or historical
   definition. `get_diner_template_schema()` describes all supported fields.
3. To create a variant, copy a suitable definition, change the requested values,
   and call `create_diner_template(slug, definition)` with a unique lower-case
   slug. Pass only the four editable keys in `definition`, not response metadata.
4. To revise, read the current template first, then call
   `update_diner_template(slug, expected_revision, definition)`. Supply the full
   definition. The server creates an immutable revision for future assignments;
   it owns `scan.version`. On 409, reread and reconcile before retrying.
5. `set_diner_template_archived(slug, expected_revision, archived)` archives or
   restores. Archived templates cannot be assigned, but existing visits still
   work. Archiving a venue default requires selecting another template explicitly
   when scheduling; it does not silently select a different default.
6. `get_briefing_defaults` and `schedule_visit` accept `template_slug` and optional
   `template_revision`. Select the inspected revision when exact contents matter.
   Do not combine `template_slug` and legacy `playbook`. Every new assignment
   freezes the complete scan and saves its own briefing. Catalogue revisions and
   archival cannot alter an assigned or submitted visit's questionnaire or scores.

Identical create/update retries are safe. Changes become available immediately
for future visits; there is no separate template publishing step. Preserve all
unrequested content when editing. The app supports rating, yes/no, yes/no/N/A
and information questions; arbitrary code, new widget types and AI scoring
formulas are not supported. Do not weaken photo requirements or scoring rules
unless the user asked. QA short is for Test Kitchen only.


## User and role administration (superadmin)

Superadmins can inspect and manage dashboard users, roles, per-venue access,
invitations, and account recovery through MCP. Regular `admin`, `operator`,
`viewer`, and `investor` callers receive `403`.

| Tool | Purpose |
| --- | --- |
| `list_users(include_inactive?)` | List dashboard users, primary `role`, `additive_roles`, `marketing_access`, `investor_access`, `venue_slugs`, `active`, and `mfa_enrolled` |
| `get_user(email)` | Inspect one user's complete role, additive access, active/MFA state, and `venue_slugs` |
| `update_user(email, role?, marketing_access?, investor_access?, venue_slugs?, active?, name?)` | Change primary `role` (`superadmin`, `admin`, `operator`, `viewer`, `investor`), toggle `marketing_access` / `investor_access`, replace `venue_slugs`, or enable/disable the account |
| `set_user_venues(email, venue_slugs)` | Replace reporting `venue_slugs` for an `operator` or `viewer` account |
| `list_invitations()` | List pending, accepted, and revoked user invitations |
| `invite_user(email, name, role, venue_slugs?)` | Invite a new or inactive user as `admin`, `operator`, or `viewer` and send the invite email |
| `revoke_invitation(email)` | Revoke any pending unaccepted invitation for `email` |
| `send_user_password_reset(email)` | Send a password-reset email to an active user |
| `reset_user_mfa(email)` | Clear TOTP MFA so the user re-enrols at next sign-in and send a notification email |

Role and scoping rules:

1. `admin` and `superadmin` accounts always see all reporting venues (`unrestricted_venues: true`); do not pass `venue_slugs` when assigning `admin` or `superadmin`.
2. `operator` and `viewer` accounts only see the reporting venues in `venue_slugs`. Discover valid reporting venue slugs with `list_venues()` first.
3. `marketing_access` grants the Sales & Marketing view; `investor_access` grants all-estate Investor P&L access. `superadmin` implicitly holds both.
4. `invite_user` creates invitations for `admin`, `operator`, or `viewer`. Once the recipient accepts, call `update_user` if they also need `superadmin`, `investor`, or `marketing_access`.
5. `update_user`, `set_user_venues`, and `revoke_invitation` send no emails; `invite_user`, `send_user_password_reset`, and `reset_user_mfa` send emails to the target address. You cannot demote or disable your own superadmin account.
