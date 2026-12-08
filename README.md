# ThatTriathlonLife — Team Dashboard

A private, invite-only race tracking and team coordination platform for ThatTriathlonLife athletes. Built to replace WhatsApp race planning and group chats with a purpose-built tool that automatically tracks IRONMAN, 70.3, and triathlon events worldwide.

---

## What It Does

**Home** — Greets each athlete by name and shows who on the team is racing this week, which races they're in, and where in the world they are on an interactive map. Race rows expand to show all entered athletes.

**Races** — A live calendar of upcoming IRONMAN, 70.3, Olympic, Sprint and other triathlon events pulled automatically from global race databases. Filter by organisation and race type, or search by name, location or type. Toggle between All Races and My Races. Click any race to see the course profile (swim/bike/run), teammates entered, race description, and a direct registration link. Enter or withdraw in one tap. Clicking "Discuss This Race" auto-creates a dedicated channel in Messages.

**Calendar** — Full year view of all upcoming races colour-coded by type.

**Team** — Roster of all active team members and their race entries.

**Messages** — Built-in team messaging replacing WhatsApp. Channels are grouped into General, Training, Groups, and Regions — mirroring the existing WhatsApp group structure — plus Race Threads auto-created when athletes discuss a race. The Announcements channel is admin-only. Supports text, image sharing, emoji reactions, Discord-style replies with quoted context, @mentions with a dedicated Mentions view and unread badge, and message editing. Also includes **Direct Messages** — private 1:1 messaging between any two athletes, accessible from the sidebar and triggered automatically from the Garage Sale "Message seller" button. Messages are real-time via Supabase subscriptions with optimistic UI for instant feedback. Unread badges update instantly via realtime, not polling. Sections are collapsible to keep the sidebar clean.

**Gear** — A three-section hub replacing the old Discounts page. **Partner Deals** — partner discount codes managed by admins in-app; shows brand logo, discount amount, copy-to-clipboard code, expiry countdown, and single-use/rolling offer badges. **Community Gear Guide** — community-sourced gear recommendations organised into categories (Swim, Bike, Run, Nutrition, Recovery, Travel, Fitness, Locations, Coffee, AV Media); each pick shows brand, model, type, link, "good for" tags, and inline reviews; any athlete can add picks and reviews; up/down voting sorts picks by community consensus. **TTL Garage Sale** — peer-to-peer marketplace for buying, selling, and trading used gear within the team; listings include photos, condition, price or trade/free, and a direct "Message seller" button that opens a DM.

**Profile** — Upload a profile photo, pick an avatar colour, update your name and WhatsApp number, view your personal race schedule grouped by month with days-to-go countdown, export your schedule to Google Calendar or Apple Calendar (.ics), and sign out.

---

## Navigation

On desktop the app uses a top navigation bar. On mobile it switches to a bottom tab bar: Home, Races, Messages, Gear, Profile.

---

## Access

Invite-only. Contact your team admin to request access. You'll receive a magic link by email — click it to sign in, no password needed. On first login you'll be asked for your name. The `welcome_team` badge is awarded automatically on first login.

---

## Architecture

```
Frontend (React + Vite)  ←→  Supabase (Auth + PostgreSQL + Storage + Realtime)
        ↕                              ↑
Vercel Serverless Fns          GitHub Actions
  /api/race-details              └── Race scraper (6am UTC daily)
  /api/embed-data
```

### Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, Vite, React Router |
| Backend / Auth / DB | Supabase (PostgreSQL + Auth + Storage + Realtime) |
| Hosting | Vercel |
| Race Data | triathlon.org API, PTO Race Calendar (scraped) |
| Race Details | Vercel Serverless Function (`/api/race-details`) |
| Geocoding | OpenStreetMap Nominatim |
| Map | OpenStreetMap Embed |
| Scraper Runtime | GitHub Actions (cron) |
| Notifications | Meta WhatsApp Cloud API *(disabled — pending Meta Business approval)* |

---

## Repository Structure

```
/
├── frontend/                       # React + Vite web app
│   ├── api/
│   │   ├── race-details.js         # Course profile from IRONMAN page
│   │   └── embed-data.js           # Public race-map embed aggregates
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Home.jsx            # Landing page — this week's races + map
│   │   │   ├── Dashboard.jsx       # Race list with filters, search, My Races toggle
│   │   │   ├── Messaging.jsx       # Team messaging — channels, replies, @mentions
│   │   │   ├── GearHub.jsx         # Gear hub — Partner Deals, Gear Guide, Garage Sale
│   │   │   ├── ProfilePage.jsx     # Profile settings + personal race schedule
│   │   │   ├── Login.jsx           # Magic link auth
│   │   │   └── CompleteProfile.jsx # First-login onboarding — awards welcome_team badge
│   │   ├── components/
│   │   │   ├── Layout.jsx          # Responsive nav — top bar (desktop) / bottom tabs (mobile)
│   │   │   ├── RaceList.jsx        # Race rows with entry toggle
│   │   │   ├── RaceDetail.jsx      # Bottom sheet — course info, teammates, discuss button
│   │   │   ├── CalendarView.jsx
│   │   │   ├── TeamRoster.jsx
│   │   │   ├── AddRaceModal.jsx
│   │   │   └── InviteModal.jsx
│   │   └── lib/
│   │       └── supabase.js
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   └── vercel.json
├── backend/
│   ├── scraper.js                  # Race scraper + race channel cleanup
│   └── package.json
├── supabase/
│   └── schema.sql
├── .github/
│   └── workflows/
│       └── scrape-races.yml        # Race scraper (6am UTC daily)
├── .env.example
├── FLUTTER_INTEGRATION.md
├── CLAUDE.md                       # AI assistant context and gotchas
└── README.md
```

---

## Local Development Setup

### Prerequisites
- Node.js 20+
- A Supabase project (free at supabase.com)
- Git

### 1. Clone the repo
```bash
git clone https://github.com/ThatTriathlonLife/team-ttl-dashboard
cd team-ttl-dashboard
```

### 2. Set up Supabase
1. Create a project at [supabase.com](https://supabase.com)
2. Run `supabase/schema.sql` in the SQL Editor
3. Run `badge-system-migration.sql` in the SQL Editor
4. Run `gear-hub-migration.sql` in the SQL Editor
5. Enable magic link auth: Authentication → Providers → Email
6. Set Site URL to `http://localhost:5173`
7. Add `http://localhost:5173/**` to Redirect URLs

### 3. Configure environment variables
```bash
cd frontend
copy .env.example .env.local
```
```env
VITE_SUPABASE_URL=https://your-project-ref.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
```

### 4. Run the frontend
```bash
npm install
npm run dev
```

### 5. Make yourself admin
```sql
UPDATE profiles SET role = 'admin' WHERE email = 'your@email.com';
```

---

## Deployment

```bash
cd frontend
vercel --prod
```

Must be run from inside `frontend/` — not the repo root. Vercel environment variables:

| Variable | Description |
|----------|-------------|
| `VITE_SUPABASE_URL` | Supabase project URL |
| `VITE_SUPABASE_ANON_KEY` | Supabase anon key |
| `SUPABASE_SERVICE_KEY` | Supabase service role key (used in serverless functions) |

### GitHub Actions

One workflow file handles the scheduled job. Add these secrets to your repo (Settings → Secrets → Actions):

| Secret | Description |
|--------|-------------|
| `SUPABASE_URL` | Supabase project URL |
| `SUPABASE_SERVICE_KEY` | Supabase service role key |
| `TRIATHLON_API_KEY` | triathlon.org API key |
| `WHATSAPP_TOKEN` | Meta system user token *(disabled)* |
| `WHATSAPP_PHONE_ID` | Meta phone number ID *(disabled)* |
| `WHATSAPP_CHANNEL_ID` | WhatsApp channel ID *(disabled)* |

The race scraper runs at 6am UTC daily and can be triggered manually via GitHub → Actions → Run workflow.

---

## Database Schema

| Table | Description |
|-------|-------------|
| `profiles` | Team members — name, email, avatar, role, WhatsApp |
| `races` | All races — name, type, date, location, coordinates, source, URL |
| `race_entries` | Which athlete is entered in which race |
| `channels` | Messaging channels — type, category (general/training/regions/interest/race), is_readonly, sort_order |
| `messages` | Messages — content, image URL, reply_to, edited_at |
| `message_reactions` | Emoji reactions on messages |
| `message_mentions` | @mention tracking per message |
| `channel_reads` | Last-read timestamps per user per channel |
| `discounts` | Partner discount codes — brand, code, amount, expiry, logo |
| `strava_activities` | Strava activity feed — retained in the DB but no longer read or written (Strava removed Dec 2026) |
| `badges` | Badge definitions — key, name, description, icon, tier (standard/elite), sort_order |
| `profile_badges` | Earned badges per athlete — athlete_id, badge_key, earned_at |
| `challenges` | Weekly challenges — title, type, target_value, sport_type, week_start, is_active, challenge_progress (JSONB) |
| `notification_log` | WhatsApp notification log — admin-only via RLS |

### Key columns on `profiles`

The Strava-era columns below remain on `profiles` but are no longer read or written by any code (Strava removed Dec 2026). They are documented here only because the columns still exist.

| Column | Description |
|--------|-------------|
| `training_streak_current` | Current weekly training streak — set by bootstrap, incremented by incremental sync |
| `training_streak_longest` | All-time longest streak |
| `training_streak_last_active` | ISO date of most recent training week — used by incremental sync to detect new weeks |
| `total_run_km` | Cumulative run distance |
| `total_bike_km` | Cumulative bike distance |
| `total_swim_km` | Cumulative swim distance |
| `total_pr_count` | Cumulative PR count |
| `total_kudos_received` | Cumulative kudos |
| `strava_bootstrap_status` | `pending` / `in_progress` / `complete` |

### Key RLS Note
The `message_mentions` SELECT policy must be:
```sql
CREATE POLICY "Read own mentions" ON message_mentions
  FOR SELECT USING (auth.uid() = mentioned_user_id);
```

### Performance
Unread message count uses a Postgres function for a single round trip:
```sql
CREATE OR REPLACE FUNCTION get_unread_counts(p_user_id uuid)
RETURNS TABLE(channel_id uuid, unread_count int) LANGUAGE sql STABLE AS $$
  SELECT
    c.id AS channel_id,
    COUNT(m.id)::int AS unread_count
  FROM channels c
  LEFT JOIN channel_reads cr ON cr.channel_id = c.id AND cr.athlete_id = p_user_id
  LEFT JOIN messages m ON m.channel_id = c.id
    AND (cr.last_read_at IS NULL OR m.created_at > cr.last_read_at)
  GROUP BY c.id
$$;
```

---

## Strava Removal (December 2026)

The Strava integration was removed in December 2026 (Strava's API terms no longer permit this use). Removed: the Training page and its Team-hub segment, the Strava connect/disconnect OAuth flow, the `/api/strava/*` serverless functions, the hourly sync (GitHub Actions workflow + backend script), weekly streaks, the badge system UI, and weekly challenges.

Retained in the database, unused: the `strava_activities` table, Strava credential columns, streak/total columns on `profiles`, and the `badges` / `profile_badges` / `challenges` tables. No data was deleted. The `#shout-outs` channel remains as a regular messaging channel; the automated announcements that used to post there ended with the sync.

---

## Messaging Architecture

- **Channel categories** — General, Training, Groups, Regions, Race Threads. Seeded to match existing WhatsApp group structure
- **Direct Messages** — private 1:1 channels (type = 'dm') stored in the same `channels` table, members tracked via `channel_members` table. Created via `create_dm_channel(other_athlete_id)` RPC (security definer, handles dedup). DM channels are excluded from team channel queries via `.neq('type', 'dm')`. Members fetched via `get_dm_peers(channel_ids[])` RPC (security definer, bypasses RLS which only allows reading own rows)
- **Announcements** — `is_readonly = true`, only admins can post, enforced at DB policy level
- **Collapsible sections** — sidebar groups collapse/expand, defaulting to General open
- **Channel icons** — colour-coded letter avatars per category (teal = General, amber = Training, purple = Groups, blue = Regions, orange = Race Threads)
- **Real-time** — Supabase WebSocket subscriptions. `messages` table must be in the `supabase_realtime` publication (run `alter publication supabase_realtime add table messages`)
- **Global message subscription** — parent-level subscription increments sidebar unread counts instantly for any channel not currently open, without polling
- **Optimistic UI** — messages appear at 50% opacity with "Sending..." label, confirmed on DB insert
- **Deduplication** — subscription skips messages already added optimistically
- **Replies** — Discord-style with quoted parent message
- **@mentions** — matched against profile names, stored in `message_mentions`, surfaced in Mentions view with pink badge
- **Edits** — inline edit on hover for own messages, marked with `(edited)` label
- **Race threads** — auto-created on "Discuss This Race", auto-deleted 14 days post-race
- **Unread badge** — `get_unread_count` (nav badge) and `get_unread_counts` (sidebar) RPCs exclude the current user's own messages so sending never triggers your own unread badge. Sidebar updates via realtime; nav badge updates via `onReadChannel` callback

---

## Race Data Sources

| Source | Coverage | Method |
|--------|----------|--------|
| triathlon.org API | Olympic, Sprint, World Tri Series | API |
| PTO Race Calendar | IRONMAN Full, 70.3 | Web scraping |

Race channels (created when athletes discuss a race) auto-delete 14 days after the race date.

---

## Useful SQL Snippets

```sql
-- Make a user admin
UPDATE profiles SET role = 'admin' WHERE email = 'your@email.com';

-- Clear badges for testing
DELETE FROM profile_badges WHERE athlete_id = (
  SELECT id FROM profiles WHERE full_name = 'Athlete Name'
);

-- Clear messages from a channel
DELETE FROM messages WHERE channel_id = (
  SELECT id FROM channels WHERE name = 'channel-name'
);

-- Delete all DM channels and their messages (cascades via ON DELETE CASCADE)
DELETE FROM channels WHERE type = 'dm';

-- Backfill welcome_team badge for all existing athletes
INSERT INTO profile_badges (athlete_id, badge_key)
SELECT id, 'welcome_team' FROM profiles
ON CONFLICT (athlete_id, badge_key) DO NOTHING;
```

---

## Roadmap

### Planned
- Race history (past races)
- Admin member management
- CSV race import

### Planned
- Push notifications for DMs and @mentions (when app is in background)
- Read receipts visible to sender ("Seen by…")
- Race history (past races)
- Admin member management
- CSV race import

### Parked
- WhatsApp notifications *(pending Meta Business approval)*
- Mobile app integration *(see FLUTTER_INTEGRATION.md)*

---

## Contributing

Private team project. Open an issue or contact the team admin for bugs and feature requests.

---

*Built for ThatTriathlonLife — Train smart, race hard, finish strong.* 🤘
