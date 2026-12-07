# Wake Atlas 🧭

A private, self-hosted atlas for GPS tracks — import KML files, file them under trips and countries, and browse them on a real map. Built as an independent archive that doesn't depend on Google Earth (or any single tool) staying available or fast.

**Live site:** https://captainonduty13.github.io/Chartroom/

---

## Why this exists

Google Earth is heavy, its desktop client is being phased out, and a lifetime of GPS tracks shouldn't live somewhere that might not be there in a few years. Wake Atlas is a small, personal alternative: a single page you host yourself, backed by a database you control, that does one thing — store and browse your own tracks — without needing anything else installed.

## Features

- **Import KML or GPX** — drag and drop one or more `.kml` or `.gpx` files. A GPX file is converted on import: its routes are stored exactly like KML routes, and the copy archived in storage is a KML written from it (see *GPX files* below). Each import produces one route per activity: a single-activity file becomes one track, and a bundled export (a Google Earth folder holding many activities) is split into one track per activity, each keeping its own name and original color. Raw per-sample GPS points and standalone markers — the "Track Points" folders and Start/End/Lap pins that Garmin exports include — are recognized and skipped.
- **Organize by trip or country** — tag each import, and switch the sidebar between grouping views at any time. A track can belong to more than one country.
- **Real map tiles** — powered by MapTiler, with a choice of Streets, Outdoor, OpenStreetMap or Satellite styles, and place names in English or the local language where a style has both versions.
- **Per-track and per-group actions** — rename, show/hide, delete, and export (KML or GPX) either one track at a time or an entire trip/country as a single bundled file.
- **Day / night chart themes**, an adjustable text size, and a collapsible sidebar.
- **Phone layout** — held upright, a phone shows the track list full-screen; make a selection, tap **Map**, and the map opens already framed on it. It works whether the browser is in its normal mobile mode or in "Desktop site" mode.
- **Private by default** — the app sits behind a login; only your own account can read or write data.
- **Backups** — a *Download full backup* item in the app, and an optional weekly copy to Google Drive (see *Backups*).

## How it's built

| Piece | What it does |
|---|---|
| **Frontend** | A single self-contained `index.html` — vanilla JavaScript, no build step, no framework. [Leaflet](https://leafletjs.com/) 1.9.4 and [supabase-js](https://github.com/supabase/supabase-js) 2.118.0 are vendored inline (copied into the file), so the only things loaded from elsewhere at run time are the fonts, the map tiles and your own Supabase project. |
| **[Supabase](https://supabase.com/)** | Postgres database (`tracks` table), file storage (original `.kml` uploads), and authentication. Row-level security restricts every table and bucket to authenticated requests only. |
| **[MapTiler](https://www.maptiler.com/)** | Basemap tiles (Streets / Outdoor / Satellite), free tier. |
| **GitHub Pages** | Static hosting, deployed straight from this repo. |

Nothing is compiled or bundled — the whole app is one HTML file you can open, read, and edit directly.

## Setting this up for yourself

If you're standing up your own copy rather than using the one above:

1. **Create a Supabase project.** In the SQL editor, create the schema:
   ```sql
   create table tracks (
     id uuid primary key default gen_random_uuid(),
     label text not null,
     trip text,
     countries text[] default '{}',
     color text,
     kml_file_url text,
     geojson jsonb not null,
     created_at timestamptz default now()
   );

   alter table tracks enable row level security;

   -- Only YOUR account may read or write. Replace the UUID with your own user's
   -- "User UID" (Authentication → Users) after step 2.
   create policy "owner full access" on tracks
     for all to authenticated
     using ((select auth.uid()) = '00000000-0000-0000-0000-000000000000'::uuid)
     with check ((select auth.uid()) = '00000000-0000-0000-0000-000000000000'::uuid);

   -- Deterministic ordering for paged loading; created_at alone has large tie
   -- groups because a bulk import shares one timestamp.
   create index tracks_created_at_id_idx on tracks (created_at, id);
   ```
   Then, under **Storage**, create a private bucket named `kml-files`, with read/insert/delete policies on `storage.objects` scoped to `bucket_id = 'kml-files'`, the `authenticated` role, and the same `auth.uid()` check.
2. **Create your login, then close the door behind you.** Under **Authentication → Users**, add yourself as a user (email + password). Then switch off **Allow new users to sign up** in the project's Auth settings ([Supabase docs](https://supabase.com/docs/guides/auth/general-configuration)). This matters: the publishable key is public, so while sign-ups are open anyone can create an account for themselves — and a policy that admits every signed-in account would then admit them too. The `auth.uid()` check above is the second lock on the same door.
3. **Get a MapTiler key.** Free account at [cloud.maptiler.com](https://cloud.maptiler.com/account/keys/) — no card required. Edit the key and list your site's domain under **Allowed HTTP origins** (for GitHub Pages: `yourname.github.io`, no `https://`), so a copy of the key lifted from the page source can't be used from other sites ([MapTiler docs](https://docs.maptiler.com/guides/maps-apis/maps-platform/how-to-protect-your-map-key/)). A restricted key won't work when the file is opened straight from disk.
4. **Wire up the frontend.** In `index.html`, set `SUPABASE_URL`, `SUPABASE_KEY` (the *publishable* key — safe to expose, since RLS is what actually protects the data), and `MAPTILER_KEY` near the top of the `<script>` block.
5. **Deploy.** Push to a public GitHub repo, then enable **Settings → Pages → Deploy from a branch → main → / (root)**. GitHub Pages requires a public repo on the free plan; that's fine here, since nothing secret lives in the code — the publishable key is meant to be public, and RLS is what actually guards the data.

## Using it day to day

- **Add a track:** the **+ Add track** button opens a file picker — choose one or more `.kml` or `.gpx` files (they can be mixed), optionally tag them with a trip name and one or more countries (comma-separated), and add. Bundled exports become several tracks automatically.
- **Browse:** the sidebar groups tracks by trip or country (toggle at the top), sorted alphabetically throughout; each group starts collapsed — click to expand. The checkbox next to a group's name shows or hides every track in it at once, and the checkbox beside the By trip / By country tabs does the same for everything. Whatever you have displayed is remembered, so the next visit reopens on the same selection.
- **Export:** the ⬇ button — on a single track, or on a whole group — offers KML or GPX. A group export bundles every track in it into one file, so a whole trip or country can be pulled out as a single archive.
- **Edit / delete:** the ✎ on a track opens an editor for its name, trip and countries; the ✎ on a trip or country heading renames that trip or country across all its tracks at once. 🗑 and ✕ delete a group or a single track.
- **Zoom to a track:** click its name. If it was switched off, that also switches it on.
- **Map style:** the **Map style** button in the header switches between Streets, Outdoor, OpenStreetMap and Satellite tiles. Under the list, **Labels: English | Local** switches the place names of the current style; the choice is remembered per style, so OpenStreetMap can stay in English while Outdoor shows local names. Where a style comes in one version only, the row just says which: Streets shows local names, OpenStreetMap is in English, Satellite has no labels. The same menu holds the day/night chart switch, the **Text size** control (85–150 %, remembered per device), **Download full backup** (see *Backups*) and the layout override described below.
- **On a phone (held upright):** the list fills the screen. Tick trips, countries or single tracks, then tap **🧭 Map** — the list closes and the map is framed on what you chose. **🧭 List** brings the list back. Tapping a track's name goes straight to the map, zoomed to that track. Turned sideways, the phone gets the side-by-side desktop layout.
- **If the layout guess is wrong for a device:** **Map style → Use phone layout / Use desktop layout** forces one; **Automatic layout** hands the choice back.

### A note on Android's "Desktop site" mode

When Chrome's **Desktop site** option is on, Chrome lays every page out 980 px wide and shrinks it to fit the screen ([Chrome developer blog](https://developer.chrome.com/blog/desktop-mode)) — which is why, before 1.7.0, Wake Atlas showed its desktop layout at roughly 40 % size on a phone in that mode. From 1.7.0 the phone layout sizes itself from the screen width, so it comes out the same physical size in either mode, and the map doubles its tiles and line widths to match. Switching the option off (⋮ menu → **Desktop site**, or Settings → Site settings → Desktop site — [Chrome help](https://support.google.com/chrome/answer/13514529)) still gives the sharpest map, because Chrome then renders at the screen's native resolution.

## Track colours

The house colours by activity are the ones the Strava sync uses, so a track looks the same however it arrived:

| Button | Colour | Strava activities |
|---|---|---|
| **Walk** | red `#ff0000` | Walk, Hike, Run, Trail run |
| **Ride** | blue `#0000ff` | E-bike ride |
| **Water** | light blue `#00ffff` | Sail, Rowing |
| **Cycle** | orange `#ffa500` | Ride, Mountain bike, Gravel ride |

The track editor (✎ on a track) has these four as buttons under *Countries*; the current one is highlighted, and **Save** applies it to the track, the list and the map. A track whose colour came from an older file and matches none of them shows no selection until you pick one. KML imports keep their own colours; GPX imports start as Walk.

## Map labels: English / Local

MapTiler's raster tiles have their place names drawn into the image, and the tile API has no language option ([MapTiler Maps API](https://docs.maptiler.com/cloud/api/maps/)). Each label language is therefore a separate map. Streets (local names) and OpenStreetMap (English) use MapTiler's standard maps. Outdoor can get both versions as **custom maps** made once in MapTiler Cloud — but note that the one custom map tried so far (an English OpenStreetMap, Dec 2026) returned only MapTiler's "Invalid key" tiles although it was published, in the same account as the key, so test one before making more:

1. In [MapTiler Cloud → Maps](https://cloud.maptiler.com/maps/), click **NEW MAP**, choose the base map (**Outdoor**, or **OpenStreetMap**), and click **Customize** to open it in Map Designer ([MapTiler guide](https://docs.maptiler.com/guides/map-design/how-to-make-custom-map-design-in-maptiler-cloud)).
2. Open **Settings** (Alt+S) → **Worldview** → **Language** and pick **English** or **Local**. *Local* uses each country's own name for places; *English* uses the English names ([MapTiler guide](https://docs.maptiler.com/guides/map-design/change-language-in-a-map/)). Leave the second-language *Translation* empty, unless you want both names on the map.
3. Save and **publish** the map ([MapTiler guide](https://docs.maptiler.com/guides/map-design/how-to-publish-a-map/)), and give it a recognisable name (e.g. "Outdoor EN"). It then appears under **My maps**.
4. Copy the map's ID: the long code in the map page's address, or in any of the links shown on that page.

Wake Atlas has room for two: **Outdoor English** and **Outdoor Local** — two of the five custom map styles the free MapTiler plan allows ([MapTiler plans](https://maptiler.com/cloud/plans)). Put the IDs into `index.html`: search for `CUSTOM_MAPS` and paste each one between its quotes (a whole link also works — the ID is picked out of it). A version whose ID is empty simply isn't offered, so the app works before, during and after this setup. MapTiler notes that published changes can take an hour or two to reach every server.

## GPX files

GPX is imported by the same rules as KML: one route per track in the file, named after the file when the file holds a single route and after each track's own name otherwise; planned routes (`<rte>`) import as routes; standalone waypoints are skipped unless the file holds nothing else.

Recording apps start a new segment (`<trkseg>`) at every auto-pause — a Samsung Health walk can hold hundreds — so a track's segments are **joined end to end into one continuous line**, the way the app itself shows the route. Repeated positions (standing still) are dropped; every other point is kept in order. Every route from a GPX file takes the **Walk** style (red); colours written in the file are ignored. Change it afterwards with the colour buttons in the track editor.

Nothing is stored as GPX. The archived file is a `.kml` with one Placemark per imported route, in the same house style the Strava sync writes (line colour at 80 % opacity, width 3, tessellated) — plus the recording's start and end time (`<TimeSpan>`) and the elevations as the third coordinate value — so it opens in Google Earth and re-imports into Wake Atlas as the same routes. Per-point timestamps and sensor data (heart rate, cadence) are not kept.

## Known limitations

- Altitude isn't captured from imported KML files (only latitude/longitude), so it won't appear in exports either, even if the original file had it. Coordinates are stored rounded to six decimal places (about 11 cm) — finer than GPS accuracy, but worth knowing if you need the raw values.
- Very large archives import fine, but a 30 MB+ file takes a little time to parse in the browser; the status message reports progress throughout.
- Geometry is fetched per track and kept for the session, so switching a large group on the first time in a session takes a moment; after that it's instant until you reload. Showing a very large selection at once still means downloading that much data.
- Native KML colors are read per-placemark on import; if a file has no style information at all, tracks fall back to an auto-assigned color palette.
- This is a single-user app by design — one login, no per-user data separation.
- The phone layout is chosen from the screen's shape and whether the device is touch-first; it has been tested in emulation at phone sizes (normal and "Desktop site"), not on every real device — hence the manual override in the Map style menu.

## Backups

Supabase's free plan makes no automatic backups ([Supabase docs](https://supabase.com/docs/guides/platform/backups)), so Wake Atlas has two of its own. Both write the same format: JSON with every column of every track — ID, name, trip, countries, colour, archived-file name, date added, Strava ID and the full geometry — compressed with gzip.

**Download full backup** (Map style menu): one file, `wake-atlas-backup-YYYY-MM-DD.json.gz`, about a sixth of the raw size. Best done on a computer: the whole archive passes through the browser's memory.

**Weekly copy to Google Drive** (`backup/WakeAtlasBackup.gs`): a Google Apps Script that runs in your own Google account. It keeps, in a Drive folder called *Wake Atlas backup*:
- `snapshots/YYYY-MM-DD/` — a full copy made once a week (in parts of 500 tracks plus a `manifest.json`); the last 4 are kept, older ones go to the Drive bin;
- `kml-archive/` — a copy of every archived `.kml`, copied once and never removed;
- `last-run.txt` — what the latest run did.

It signs in as you, so it sees exactly what the app sees. Set-up, in the browser:
1. Go to [script.google.com](https://script.google.com), click **New project**, and name it "Wake Atlas backup".
2. Replace everything in `Code.gs` with the contents of `WakeAtlasBackup.gs`, and save.
3. Click **Project Settings** (the gear, on the left) → **Script Properties** → **Add script property**. Add `WAKE_EMAIL` (your Wake Atlas login email) and `WAKE_PASSWORD` (its password), then **Save script properties** ([Google docs](https://developers.google.com/apps-script/guides/properties)).
4. Back in the **Editor**, choose `runBackup` in the function list at the top and click **Run**. Google asks you to authorise the script: **Review permissions**, pick your account; because it's your own unpublished script, Google shows "This app isn't verified" — click **Advanced** → **Go to Wake Atlas backup (unsafe)** → **Allow**. The first run makes the first snapshot and starts copying the archived files.
5. Choose `installDailyTrigger` and click **Run** once. From then on `runBackup` runs every day at about 3 a.m.; on most days it only copies new archived files, and once a week it makes a snapshot. If a run fails, Google emails you.

A run may last at most 6 minutes ([Google quotas](https://developers.google.com/apps-script/guides/services/quotas)), so the first copy of the archived files (about 230 MB) finishes over a few runs; run `runBackup` by hand a few times to speed that up. Expect roughly 200 MB of Drive space for snapshots plus the archive. A weekly snapshot downloads the whole database once (about 170 MB before compression), well within Supabase's free data transfer. If you change your Wake Atlas password, update `WAKE_PASSWORD`.

**Restoring.** The backup files hold every column in the database's own shape, so tracks go back with their original IDs, names, tags, dates and Strava IDs (the format was checked against the live table on 7 Dec 2026). A restore is a one-off database job — insert the `tracks` array of each file into `public.tracks`, e.g. with `jsonb_populate_recordset`; Claude with the Supabase connector can do it. Files in `kml-archive/` can also simply be re-imported with **+ Add track**.

## Security notes

- **What is public:** everything in `index.html`, including the Supabase URL, the publishable key and the MapTiler key. None of these is a secret; the data is protected by the login plus row-level security, and the map key by its allowed-origins list.
- **What must be true in Supabase:** sign-ups disabled, and the policies on `tracks` and on the `kml-files` bucket limited to your own user ID (see setup, steps 1–2). All of this is in place for the live project as of 7 Dec 2026 (checked: your account sees every track and file, any other account sees none). Check again after any change to the project.
- **The Strava sync** runs on the server with the service role, which isn't subject to these policies, so it is unaffected by them.
- **Third-party code:** Leaflet and supabase-js are pinned copies inside the file (versions above), not live CDN links, so the app runs the same code until you deliberately replace it. To update supabase-js, take `dist/umd/supabase.js` from the npm package of the version you want and replace the block marked `supabase-js <version>` in `index.html`.
- **Names are data, not markup:** track, trip and country names are escaped everywhere they are shown, so a name containing HTML is displayed as text.

## Version

**1.11.0** — shown at the top of the track list, and in the comment on the first line of `index.html`.

- 1.11.0 — **GPX segments joined, house colours.** A GPX track's segments (one per auto-pause) are joined into one continuous line instead of being drawn with gaps; GPX imports always take the Walk colour, and the archived KML uses the Strava sync's house style. The track editor has **Walk / Ride / Water / Cycle** colour buttons.
- 1.10.1 — OpenStreetMap now uses MapTiler's standard OpenStreetMap layer, which is in English; the English custom map set up in 1.9.0 is no longer used (it only ever returned "Invalid key" tiles). A style with a single label version shows it as text in the menu instead of a greyed-out button.
- 1.10.0 — **backups.** *Download full backup* in the Map style menu saves the whole database as one compressed file, and `backup/WakeAtlasBackup.gs` keeps a weekly copy in Google Drive (see *Backups*). The database and file-storage rules now admit only the owner's account, and sign-ups are off.

- 1.9.0 — **GPX import.** `.gpx` files can be imported alongside `.kml`; each is converted to KML on import and archived as `.kml` (see *GPX files* above). **OpenStreetMap in English** is now live, using the custom map made in MapTiler Cloud.

- 1.8.0 — **map labels in English or the local language.** The Map style menu has a new **Labels: English | Local** switch, remembered per style, and an **OpenStreetMap** style. Because raster tiles carry their labels in the image, the English and local versions are separate MapTiler maps — see *Map labels: English / Local* above for the one-time setup. No new libraries; the page is about 6 KB larger.

- 1.7.0 — **phone layout, text size, and a review pass over the whole code.**
  - *Phone:* held upright, the track list is now full-screen and the map appears when the compass button (labelled **Map** / **List**) closes it, framed on the current selection. Text and touch targets are sized for a phone — in normal mobile mode and in Android's "Desktop site" mode alike (see the note above). A **Text size** control (85–150 %) and a manual phone/desktop layout switch live in the Map style menu.
  - *Security:* supabase-js is now a pinned copy inside the file instead of "whatever version 2 the CDN serves today"; attribution links open with `noopener`. Setup instructions now restrict the database and storage policies to the owner's user ID and call for sign-ups to be switched off.
  - *Stability:* deleting now removes the database rows first and the archived file second (a failed delete could previously destroy the original `.kml` of tracks that were still there), skips tracks that have no archived file, and keeps the list in step with the server if a large group delete stops part-way. An import that fails part-way now keeps and reports the tracks that were saved. A group switched off while its geometry was still loading no longer leaves stray lines on the map, and tracks whose geometry couldn't be loaded are unticked again. Signing out in another tab, or an expired session, returns the app to the login dialog instead of leaving it running with every save refused. Network failures at login, on save and on export are reported instead of leaving a button stuck. The same file can be picked again after a failed import.
  - *Smaller things:* imports no longer download their own geometry back after uploading it; the list keeps its scroll position after an edit, rename or delete; map popups always show a track's current name and trip; clicking a hidden track's name switches it on before zooming, and zooming to a short track goes in closer (up to zoom 16, was 12); the map opens on the remembered selection instead of a world view; menus stay on screen and close with Esc; lines are easier to tap on a touch screen; the stats row shows how many tracks are on the map, and the version. Duplicate and dead code removed, and all sizes moved to one scale so the whole interface resizes together.

- 1.6.2 — **removed the header pinning added in 1.5.0**, which was inflating and shifting the header on phones so that it covered the track list's stats row and tabs. The mobile drawer now shares a layout cell with the map instead of being offset by a measured header height, so it always sits directly below the header whatever its size. The day/night switch has moved into the Map style menu — which now also ticks the active style — leaving three buttons in the header and comfortable spacing even at full label length.
- 1.6.1 — **mobile layout fixes.** The track list's stats row and the By trip / By country tabs were hidden behind the header on phones — the panel now starts below it and is sized from the header's measured height, so it stays correct across orientation and font-size changes. The header itself is compact on phones (shorter button labels on narrow screens) instead of wrapping onto two lines, the panel is wider and scaled up about 125% for touch, and it scrolls to the last row clear of the home indicator. The tagline is gone and the compass now serves as the panel toggle.
- 1.6.0 — **trip and country are now editable.** The pencil on a track opens an editor for its name, trip and countries together (it previously renamed only). A matching pencil on a trip or country heading renames that trip, or that country, across every track in it at once — useful for filing a batch of auto-imported tracks that arrived as "Unspecified". Renaming a country leaves each track's other countries untouched and won't create duplicates. All edits write straight to the database.
- 1.5.0 — **geometry is now loaded on demand.** Startup fetches only track names and tags — about a tenth the cost — so the sidebar appears almost immediately; the actual route geometry is fetched only for tracks being drawn, whether at startup, when a box is ticked, when zooming to a track, or when exporting. **Your display selection is remembered between sessions**, so the app reopens showing what you last had on rather than everything. A first visit to an archive larger than 300 tracks starts with nothing drawn and says so; use the checkbox beside the By trip / By country tabs to show everything in one click. On mobile, the top bar now stays pinned and readable even if the device overrides the page-zoom lock, so the sidebar toggle is always reachable.
- 1.4.1 — **fixed "statement timeout" on load.** Each page of 1,000 tracks took the database several seconds just to decompress and serialize their geometry, exceeding the 8-second query limit. Pages are now 200 rows. Also made pagination deterministic: tracks are ordered by `created_at, id` rather than `created_at` alone, which had tie groups of several hundred rows from bulk imports and so could silently skip or repeat rows across page boundaries. Added a matching database index, and the loading message now shows a running count against the total.
- 1.4.0 — **performance rework for large archives.** Past roughly 4,000 tracks, showing or hiding a whole group became unusably slow and could leave groups stuck part-selected: every toggle re-scanned the full track list per track, rebuilt every sidebar row, and drove one SVG element per route. Tracks are now looked up by index, sidebar rows are built only when a group is expanded, visibility changes update just the affected checkboxes, and the map draws to canvas instead of the DOM. Added a global show/hide checkbox beside the By trip / By country tabs, and locked page zoom on mobile so a pinch gesture zooms the map rather than scaling the sidebar and header out of alignment.
- 1.3.1 — **fixed a 1000-track ceiling on loading.** Supabase caps a single query at 1000 rows, so any archive larger than that was only partly loaded — the rest stayed in the database but never appeared in the app. Tracks are now fetched page by page with no practical limit, with a running count shown while loading.
- 1.3.0 — **large-archive imports now work.** Tracks are saved to the database in small batches instead of one request, so a multi-hundred-track file (previously silently rejected as a single oversized request) imports correctly. Added live import status — reading, parsing, archiving, and a running "saving N of M" count — plus a clear success or failure message at the end. If the original `.kml` can't be archived to storage, the tracks still import and the app says so rather than failing the whole import. Coordinates are stored rounded to ~11cm, well below GPS accuracy, which trims large files. Sidebar now sorts everything alphabetically (trips, countries, and tracks within each), using natural number ordering so "10" follows "9".
- 1.2.1 — a file that imports as a single route is now named after the file, rather than taking the generic placemark name (Garmin writes "Track") from inside it. Bundles still keep each activity's own name.
- 1.2.0 — **one route per import.** Standalone point markers (Garmin's Start / End / Lap pins, waypoints) are no longer imported as tracks; only actual paths are. A bundled export still yields one route per activity inside it. Also fixed batch group delete failing on large groups (the delete is now chunked, so a group of any size works).
- 1.1.3 — raw GPS sample points in a "Track Points" folder are no longer imported as hundreds of separate tracks; coordinates written with a space after the comma (`103.79, 1.28`) now parse correctly; sidebar collapse no longer blanks the map.
- 1.1.2 — first attempt at the sidebar-collapse map fix (superseded by the 1.1.3 CSS fix).
- 1.1.1 — corrected the Satellite map style from the deprecated `satellite-v2` tile ID to the current `satellite-v4`.
- 1.1.0 — collapsible sidebar, batch group actions (select-all, export, delete), default-collapsed trip/country groups, MapTiler map-style picker (Streets/Outdoor/Satellite), header reorganization, mobile layering fix, versioning and this README.

---

Built collaboratively with Claude (Anthropic), in conversation, over several sessions.
