# CLAUDE.md — AI Assistant Context for Team TTL Dashboard

This file gives Claude the critical context needed to work on this codebase without re-learning it from scratch each session. Read this before touching any file.

---

## Project Summary

Private invite-only team dashboard for ThatTriathlonLife athletes. React + Vite frontend, Supabase backend, Vercel hosting, GitHub Actions for scheduled jobs. See README.md for full architecture.

The owner is **Zack Godwin** — he is an admin athlete. Most testing and debugging is done against his account.

---

## Critical Architecture Decisions

### Strava — Removed (Dec 2026)

The Strava integration (Training page, `/api/strava/*` sync + refresh, hourly GitHub Actions workflow, backend sync script, streaks, badges UI, weekly challenges) was removed in December 2026. Do not re-add sync/badge/challenge logic. The `strava_activities` table, Strava credential columns, streak/total columns on `profiles`, and the `badges` / `profile_badges` / `challenges` tables remain in the database, unused — no schema changes were made.

### Deployment

Must deploy from `cd frontend && vercel --prod`. Running `vercel --prod` from the repo root fails with exit code 127 (vite not found) because node_modules are inside `frontend/`.

---

## Database Gotchas

### Strava-era tables and columns (retained, unused)
- `challenges`, `badges`, `profile_badges`, `strava_activities` tables and the streak/total/credential columns on `profiles` still exist but are no longer read or written (Strava removed Dec 2026). Leave them in place.

---

## Gear Hub Architecture

### GearHub.jsx — Three-tab page at /discounts

The "Discounts" route now renders `GearHub.jsx`, a three-tab page. The nav label is "Gear" (updated in `Layout.jsx`). Route path stays `/discounts` to avoid breaking bookmarks and the mobile bottom nav.

**Tab 1 — Partner Deals**
Exact `Discounts.jsx` logic preserved verbatim. Fields: `brand`, `code`, `amount`, `description`, `category`, `color`, `expiry`, `single_use`, `note`, `active`, `sort_order`, `logo_url`. Logo uploads go to the `logos` Supabase Storage bucket. Soft-delete via `active = false`.

**Tab 2 — Community Gear Guide**
Four tables: `gear_categories`, `gear_picks`, `gear_pick_votes`, `gear_pick_reviews`.
- Categories are seeded (10 TTL categories) — admins can add more
- `gear_picks.good_for` is a `text[]` of preset tags — enforced frontend only (chip selector), not by DB constraint
- Votes: `gear_pick_votes` has composite PK `(pick_id, athlete_id)` with a `direction` column (up/down). Toggling a vote deletes the row; switching direction upserts
- Sort order: picks sorted by net score (up votes minus down votes) descending
- Reviews: multiple per pick, any athlete can add, author or admin can delete

**Tab 3 — Garage Sale**
One table: `garage_listings`. Images upload to `garage-images` Supabase Storage bucket (public, 5MB limit).
- Upload path: `{seller_id}/{timestamp}.{ext}` — must match the storage RLS policy `(storage.foldername(name))[1] = auth.uid()::text`
- Storage also requires a SELECT policy on `storage.objects` for `garage-images` — without it, `upsert: true` uploads fail with RLS error even though the bucket is public
- "Message seller" button calls `create_dm_channel` RPC then navigates to `/messages?dm={channelId}`
- `GearHub` root accepts `profile` as a prop from `App.jsx` — do NOT re-fetch profile inside `GearHub` (caused RLS failures on garage listing inserts when profile was null on first render)

### DM System

**New tables:** `channel_members(channel_id, athlete_id, joined_at)`

**New RPC functions (both security definer):**
- `create_dm_channel(other_athlete_id uuid) → uuid` — finds existing DM channel between caller and target, or creates one. Returns the channel ID. Requires `channels.type` and `channels.category` check constraints to include `'dm'`
- `get_dm_peers(p_channel_ids uuid[]) → table(channel_id, id, full_name, avatar_color, avatar_url)` — returns all members of given DM channels. Security definer needed because RLS on `channel_members` only allows reading own rows, blocking the recipient lookup

**Critical DM gotchas:**
- `channels` table has check constraints on both `type` and `category` columns. Both must include `'dm'` as a valid value or `create_dm_channel` will fail with a check constraint violation
- `channel_members` INSERT policy only allows `auth.uid() = athlete_id` — so inserting the other person's membership row must be done inside the `security definer` function
- All team channel queries must add `.neq('type', 'dm')` to exclude DM channels from sidebar groups
- `get_unread_count` and `get_unread_counts` RPCs must exclude `athlete_id = p_user_id` from message counts, otherwise senders see their own messages as unread
- The `messages` table must be added to the `supabase_realtime` publication: `alter publication supabase_realtime add table messages`. Without this, the global sidebar unread subscription won't receive events
- `onMarkRead` in `MessageThread` only fires after send (not on every incoming realtime message) — the `channel_reads` upsert uses `now() + 1 second` to ensure the just-sent message always falls before `last_read_at`

---

## Common Tasks

### Clearing a channel's messages
```sql
DELETE FROM messages WHERE channel_id = (
  SELECT id FROM channels WHERE name = 'channel-name'
);
```

### Deleting all DM channels (test cleanup)
```sql
DELETE FROM channels WHERE type = 'dm';
```
Cascades to `channel_members` and `messages` automatically.

### Clearing all gear picks for a category (test cleanup)
```sql
DELETE FROM gear_picks WHERE category_id = (
  SELECT id FROM gear_categories WHERE name = 'Swim'
);
```

---

## File Ownership — What Lives Where

| Concern | File |
|---------|------|
| Welcome badge award | `CompleteProfile.jsx` |
| Gear hub — Partner Deals, Gear Guide, Garage Sale | `GearHub.jsx` |
| Team messaging + DMs | `Messaging.jsx` |
| Responsive nav — top bar (desktop) / bottom tabs (mobile) | `Layout.jsx` |

---

## Style Guide

- **Component styles** — inline style objects named `S` at the top of each file. No CSS modules, no Tailwind.
- **Colours** — `#00C4B4` (teal/primary), `#FF3D8B` (pink), `#E8B84B` (amber/challenge), `#FF5A1F` (orange), `#161616` (card bg), `#1a1a1a` (modal bg)
- **Typography** — `Barlow Condensed` for headings/labels/buttons, `Barlow` for body text
- **Modal pattern** — match `AddRaceModal.jsx` / `InviteModal.jsx`: fixed overlay, `#1a1a1a` bg, coloured `borderTop`, Barlow Condensed title, cancel + submit buttons right-aligned
- **Admin pattern** — match the `DiscountModal` in `GearHub.jsx` for any new admin UI
- **No markdown in messages** — the messaging UI does not render markdown. Do not put `**bold**` in message strings.
