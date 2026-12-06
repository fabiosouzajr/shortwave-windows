# Favorites: rename, red heart, confirm removal, genre sections

## Intent
Users with many saved stations find the saved-stations page hard to navigate.
The request bundles four changes:

1. Call the saved-stations collection "Favorites" instead of "Library".
2. The heart shows red when the station is a favorite.
3. Removing a favorite asks for confirmation first.
4. The Favorites page is organised into genre sections ("Jazz", "Rock", …)
   that the user scrolls through. Similar genres are grouped into one
   category (Jazz + Smooth Jazz, Rock + Classic Rock, Classical + Classical
   Music, Lounge + Chillout).

Success: someone with 100+ favorites can scroll to "Jazz" and see all their
jazz stations together, and can move a station to another category when the
automatic choice is wrong or missing.

## Current state
- **Page:** `SwLibraryPage` (`src/ui/pages/library_page.rs`,
  `data/gtk/library_page.ui`). Its title is "Shortwave", not "Library". One
  `GtkGridView` (`max_columns 3`, CSS class `station-grid`) over
  `SortListModel(library.model(), SwStationSorter)`. The ☰ menu has a
  "Sorting" submenu (Name, Language, Country, State, Bitrate; ascending or
  descending), saved in settings `library-sorting` and `library-sorting-type`.
  Clicking a card opens `SwStationDialog`.
- **Heart:** exists only in the player view
  (`data/gtk/player_view.ui:214`, `src/ui/player/player_view.rs:140-170`).
  Outline heart with the tooltip "Add to Library" when the station isn't
  saved. Filled heart, tooltip "In Library" and **insensitive** when it is.
  Clicking adds the station and shows the toast "Station added".
- **Removal:** only through the station dialog's "Remove From Library" button
  (`station_dialog.rs:299`). It removes immediately, with no confirmation.
- **Storage:** SQLite table `library (uuid, is_local, data, favicon)`, where
  `data` is the station's metadata as JSON. `SwLibrary::update_data`
  refreshes metadata from radio-browser on startup and writes each row back
  with `queries::update_station`, which is a `replace_into` of a whole
  `StationEntry` built by `StationEntry::for_station(&station)`.
- **Station objects:** `SwStationModel` is keyed by UUID. The player reuses the
  library's `SwStation` instance when one exists (`player.rs:591`), but
  search results and dialogs opened from search use separate instances with
  the same UUID.
- **Genre data:** radio-browser has no genre field, only free-form
  comma-separated `tags` (`StationMetadata::tags`). Local stations have no
  tags.
- **Toolkit:** GTK ≥ 4.16 and libadwaita ≥ 1.7. `GtkGridView` cannot draw
  section headers; only `GtkListView` and `GtkColumnView` can.

## What the radio-browser data shows
Snapshot taken 2026-12-06: 67,182 working stations (`hidebroken=true`).
It is saved at `wip/genre-analysis/radio-browser-2026-12-06.sqlite` (ignored by
git), next to the analysis scripts (`classify-final.js` holds the rules below
in JavaScript).

- **26% of all stations have no tags.** Among the 2,000 most-voted stations
  (the kind people save), 24% have no tags at all, including Radio Paradise,
  Kiss FM and Europa Plus, and another 10% have only place or filler tags
  (`usa`, `music`, `radio`).
- **Tag order carries no meaning.** radio-browser stores tags alphabetically
  (99.7% of multi-tag stations), so the "first tag" can't be the main genre.
- **Tags are messy:** places (`usa`, `south-america`), languages, filler
  (`music`, `fm`), uploader names (`moi merino`, on 851 stations), several
  genres in one tag (`club dance electronic house trance`,
  `classic rock; alternative rock indie`), and Spanish and Portuguese variants
  (`clásicos`, `noticias`).
- **"classic" is not classical.** `classic rock` (791) and `classic hits` (745)
  outnumber `classical` (1,185 including all its uses). The bare tag
  `classic` is about half classical music and half rock or oldies, and
  `classics` is mostly oldies.
- With the category map below, **66% of the top 2,000 stations get a
  category automatically** (60% of tagged stations overall). **34% of those
  match two or more categories**, most often Pop plus something else. The
  priority order settles them predictably, but a few are arguable (SWR3,
  tagged `news, pop, rock`, lands in Rock).
- What the map leaves in "Other" is almost entirely place and filler tags
  (`usa`, `south-america`, `de`, `music`), not missing genres. The only
  genre-like leftovers are small ("world music", "bollywood", "arabic").
  See "4e. How many sections this produces" for the prototype results.
- *Correction:* an earlier version of the analysis scripts lost the
  backslashes in `\p{L}` and `\w` (ordinary JS strings), so word boundaries
  weren't enforced. The numbers above were recomputed with the fixed rules
  in `wip/genre-analysis/genre-prototype.html`.

So a fixed category map gets most stations right, and a per-station override
is needed for the untagged third and the debatable cases.

## Goals
- The visible word "Library" becomes "Favorites" everywhere a user sees it in
  the app.
- The player-view heart is red when the station is a favorite and stays
  clickable. Clicking it then asks to confirm removal.
- Every removal of a favorite asks for confirmation. Adding stays one click.
- The Favorites page shows one section per genre category, each with a header
  and the usual station cards. Stations with no category go in "Other", last.
- Each favorite appears in exactly one section.
- The user can change a favorite's category from the station dialog, and can
  set it back to automatic. The choice survives restarts and metadata
  refreshes.

## Non-goals
- No genre sections or genre filters on the Browse/Search page.
- No user-defined categories (the user picks from the fixed list).
- No collapsible sections, jump-to-genre list or genre filter chips.
- No change to the existing sorting options. They keep working inside each
  section.
- No renaming of internal names: Rust types (`SwLibrary`, `SwLibraryPage`),
  the `library` table, settings keys (`library-sorting`), resource paths and
  the navigation tag `library` all stay. Changing them would put saved data
  and settings at risk for no visible gain.
- No editing of `.po` translation files (see Constraints).
- No heart on the station cards, the mini player or the bottom player bar.

## Anti-goals
- Never lose a user's saved stations or genre choices. That includes during
  the database migration and on every metadata refresh.
- No removal without a confirmation step, and no confirmation when adding.
- No fetching of genre data from any service other than radio-browser, and no
  network calls to decide a category. The category comes from the cached tags
  only.
- A station must never appear in two sections at once.

## Constraints
- **Translations:** about 40 `.po` files translate the old strings. Changed
  English strings fall back to English until translators update them, which
  is accepted. New strings (category names, dialog text) are wrapped in
  `i18n()` or marked `translatable="yes"` as usual.
- **Database:** the change goes through a new Diesel migration under
  `data/database/migrations/` (pattern: `YYYY-MM-DD-HHMMSS_<name>/up.sql` and
  `down.sql`), and `src/database/schema.rs` is updated to match. Existing rows
  must keep their data.
- **Refresh wipes columns it doesn't know about:** `update_station` replaces
  the whole row. Any new column has to be carried on `SwStation` and written
  by `StationEntry::for_station`, or every startup refresh resets it.
- Follow the project's bug and feature workflow in `CLAUDE.md`: a feature
  branch, `cargo clippy --locked && cargo test --locked` clean against
  `main`, and a CHANGELOG `[Unreleased]` entry. Don't mark anything as checked
  in `docs/WINDOWS-PORT-STATUS.md` unless it was checked in the running app.

## Approaches (genre assignment): option 1 chosen by the user
1. **Built-in category map plus a per-station override (chosen).** The app
   picks a category from the station's tags. The user can choose a different
   one in the station dialog, and that choice is stored per favorite. Fixes
   the untagged third and the debatable cases. Costs a migration and a
   dialog row.
2. **Built-in map only.** No database change and no new UI, but about a third
   of a typical Favorites list would sit in "Other" with no way to move it.
   Rejected.
3. **A station in every category it matches.** Nothing is ever "wrong", but
   37% of matched stations would appear two or more times, which makes the
   page longer. That works against the reason for the feature. Rejected.

Also considered and dropped before the shortlist: using the first tag as the
genre (meaningless, because tags are alphabetical), sections per raw tag
(thousands of near-duplicate sections), and clustering tags automatically at
runtime (unstable and impossible to explain to users).

## Design

### 1. Rename "Library" to "Favorites"
User-visible strings to change:

| Where | Old | New |
|---|---|---|
| `library_page.ui` page `title` | Shortwave | Favorites |
| `player_view.ui:217`, `player_view.rs` | Add to Library | Add to Favorites |
| `player_view.rs` (favorite state) | In Library | Remove from Favorites |
| `station_dialog.ui:91` | _Add to Library | _Add to Favorites |
| `station_dialog.ui:108` | _Remove From Library | _Remove From Favorites |
| `station_dialog.ui:128` | This station exists only in your library, and is not part of the public database | This station exists only in your favorites, and is not part of the public database |
| `add_station_dialog.ui:95` | This station will only be added to your library. … | This station will only be added to your favorites. … |
| `metainfo.xml.in.in:17` and `:64` | Create your own library where you can add your favorite stations | Save your favorite stations and browse them by genre |

- *My call:* the page title becomes "Favorites", so the new name appears
  where people look. The empty-state "Welcome to Shortwave" stays.
- *My call:* past release notes in the metainfo (lines 141–212) are history
  and stay as they are.
- The builder should grep for any user-visible "library" this table missed
  (tooltips, accessibility labels, help overlay) and apply the same rule.

### 2. Red heart in the player view
- Not a favorite: `heart-outline-thick-symbolic`, normal colour, tooltip "Add
  to Favorites". Click: add the station and show the toast "Station added"
  (as today).
- Favorite: `heart-filled-symbolic`, red, tooltip "Remove from Favorites",
  **sensitive** (today it is insensitive). Click: open the confirmation
  dialog (section 3).
- Red comes from a CSS class (e.g. `favorite`) on `library_button`, added and
  removed in `update_library_button`. The colour uses a libadwaita palette
  variable (e.g. `--red-3`, with a matching shade in `style-dark.css` if
  needed). The builder picks the shade so the heart is clearly red and keeps
  enough contrast on the circular button in light and dark themes.
- The refresh triggers stay: player `station` notify and library-model
  `items-changed`.

### 3. Confirm removal
- One shared helper (e.g. `SwApplicationWindow::confirm_remove_favorite(&station)`
  or a function in `src/ui/`) used by both the player heart and the station
  dialog's "Remove From Favorites" button.
- `adw::AlertDialog` (already used in `window.rs` and `display_error.rs`):
  - Heading: "Remove from Favorites?"
  - Body: "“{station name}” will be removed from your favorites."
  - For a local station (`is_local`), add: "This station isn't in the public
    database, so it can't be found again in search." (*My call:* removing a
    local station can't be undone by searching, so the dialog says so.)
  - Responses: "Cancel" (default and close response) and "Remove"
    (`ResponseAppearance::Destructive`).
- On "Remove": `library.remove_stations(vec![station])`. The station dialog
  closes afterwards, as today. On "Cancel" nothing changes and the station
  dialog stays open.
- Removal is by UUID (`SwStationModel::remove_station`), so it works whether
  the caller holds the library's instance or a search instance.
- Removing a favorite also drops its genre override, because the row is
  deleted. Re-adding starts again on automatic. Accepted.
- Clicking a station card still opens the station dialog. Adding stays one
  click everywhere, with no dialog.

### 4. Genre categories

**4a. The category list and rules** (new module, e.g. `src/api/genre.rs`,
pure functions and unit-tested)

`enum SwGenre` with a stable ASCII id (stored in the database and never
shown), a translatable display name, and its matching patterns. **Priority
order** below: when a station's tags match several categories, the one listed
first wins. Specific genres come first, broad ones (Pop, Sports, News & Talk)
last.

| # | id | Name | Tags that match (whole words or phrases, case-insensitive) |
|---|---|---|---|
| 1 | `christmas` | Christmas | christmas, xmas, navidad, weihnacht…, noël, holiday music |
| 2 | `kids` | Kids | kids, children, kinder, niños, infantil |
| 3 | `religious` | Religious | christian…, cristiano/a, gospel, worship, religio…, catholic, católica, islam…, quran, coran, bible, church, sermon, preaching, praise, devotional, bhajan, sufi, jewish |
| 4 | `classical` | Classical | classical, clásica, clasica, classica, classique, klassik, opera, ópera, baroque, barock, symphon…, orchestra…, chamber music, early music |
| 5 | `jazz` | Jazz | jazz (covers smooth jazz, vocal jazz, nu-jazz, …) |
| 6 | `blues` | Blues | blues |
| 7 | `metal` | Metal | metal, heavy metal, death metal, black metal, thrash |
| 8 | `latin` | Latin | latin, latino, latina, latin pop/music/hits/rock/urban, salsa, reggaeton, reguetón, cumbia, bachata, merengue, vallenato, tropical, banda, grupera, grupero, norteño/a, ranchera, mariachi, regional mexican(a/o), música regional (mexicana), música mexicana, traditional mexican music, música popular mexicana, regional music, bolero, tango, samba, forró, sertanejo, bossa nova, mpb, axé, pagode, kizomba, kuduro |
| 9 | `reggae` | Reggae | reggae, ska, dub, dancehall |
| 10 | `hiphop-rnb` | Hip-Hop & R&B | hip hop, hip-hop, hiphop, rap, r&b, rnb, r n b, urban, trap |
| 11 | `soul-funk` | Soul & Funk | soul, funk, motown |
| 12 | `country-folk` | Country & Folk | country, folk, bluegrass, americana, celtic |
| 13 | `chillout-lounge` | Chillout & Lounge | chill…, lounge, ambient, downtempo, relax…, easy listening, smooth, new age, meditation, sleep, instrumental |
| 14 | `dance-electronic` | Dance & Electronic | disco, dance, electronic…, electro, edm, house, techno, trance, drum and bass, drum n bass, dnb, eurodance, club, dubstep, breakbeat, hardstyle, progressive house, progressive trance, minimal, idm, synthwave, psytrance |
| 15 | `rock` | Rock | rock (covers classic rock, pop rock, …), punk, grunge, alternative, indie, new wave, post-punk, shoegaze, garage |
| 16 | `oldies-decades` | Oldies & Decades | oldies, retro, nostalgi…, classic hits, classics, clásicos, golden, evergreen, recuerdo, decades (60s, 80's, 1980s, 2000s, 80er, …) |
| 17 | `pop` | Pop | pop, top 40, top40, top hits, hits, charts, adult contemporary, hot adult contemporary, contemporary hits (radio), chr, mainstream, schlager, balada(s), love songs, romantic, romántica, k-pop, j-pop |
| 18 | `sports` | Sports | sport(s), deporte(s), football, soccer, fútbol |
| 19 | `news-talk` | News & Talk | news, talk, noticias, información, information, info, radio hablada, public radio, npr, bbc, politics, current affairs, spoken word, comedy, culture, cultural, education, nachrichten |
| — | `other` | Other | anything that matches nothing, including stations with no tags |

`…` means "and longer forms of this word" (e.g. `relax…` also matches
`relaxing`). In the real patterns these are written `[a-z]*`. Don't use `\w`:
it treats accented letters differently in JS and in Rust's `regex`, so the
rules would behave differently from the prototype. Plain phrases need no
wildcard (`christian contemporary` already matches `christian`).
*Dropped after prototyping:* `irish` (matches place and language tags, not
music), bare `progressive` (it matches "progressive talk" news stations), and
`goa` (a place).

**Matching rules:**
1. Split `metadata.tags` on `,` `;` `|` `/` `+`, trim, lowercase, drop empty
   pieces. (Don't split on `&`, so `r&b` and `drum & bass` survive.)
2. A pattern matches a tag when it appears as a whole word or phrase: the
   characters before and after it are not letters (Unicode-aware, so
   `western-europe` doesn't match `western`, `popular` doesn't match `pop`,
   but `k-pop` and `pop rock` do). The `regex` crate is already a dependency.
   Compile the patterns once.
3. The station's category is the highest-priority category matched by any of
   its tags. No match → `other`.
4. The bare tags `classic`, `classic music` and similar do **not** match
   Classical. `classic X` falls into X's category (`classic rock` → Rock,
   `classic country` → Country & Folk), and `classics` → Oldies & Decades.
5. Place, language and filler tags are simply not in any pattern, so they
   are ignored.

*My calls in the table:* the category list, its order, and Christmas, Kids
and Religious ranking above music genres (a Christian rock station is
"Religious" to most listeners). Builder may tune individual patterns using the
snapshot and the analysis scripts, but must keep the listed groupings (Jazz +
Smooth Jazz, Rock + Classic Rock, Classical + Classical Music, Lounge +
Chillout) and the "classic is not classical" rule.

**Unit tests** (in the module, real tag strings from the snapshot):

| Tags | Expected |
|---|---|
| `jazz,smooth jazz` | Jazz |
| `easy listening,jazz,smooth jazz` (101 Smooth Jazz) | Jazz |
| `classic rock` | Rock |
| `classical,classical music` | Classical |
| `classic` | Other |
| `classic hits,oldies` | Oldies & Decades |
| `chillout,lounge` | Chillout & Lounge |
| `club dance electronic house trance` (one tag, spaces) | Dance & Electronic |
| `classic rock; alternative rock indie` | Rock |
| `news,pop,rock` (SWR3) | Rock |
| `hits,latin pop,top 40` | Latin |
| `usa,united states,music` | Other |
| `western-europe,talk` | News & Talk |
| `popular` | Other |
| `alaska`, `dubai` (must not match `ska`, `dub`) | Other |
| `k-pop`, `pop rock` | Pop, Rock |
| `latinoamérica` (a place tag) | Other |
| `80's`, `1980s`, `80er` | Oldies & Decades |
| empty string | Other |

**4a-2. How `genre.rs` works**

The module is pure logic: no GTK, no database, no network. It answers one
question, "which category does this tags string belong to?", so it can be
unit-tested without a display. The working JavaScript version of the same
logic is the `Genre` block of `wip/genre-analysis/genre-prototype.html`; the
Rust port should behave identically on the test table above.

```
radio-browser tags string          "easy listening,jazz,smooth jazz"
        │  split_tags()            ["easy listening", "jazz", "smooth jazz"]
        ▼
for each category, in priority order (Christmas … News & Talk):
   does any tag match this category's regex?      Jazz  → yes, stop
        ▼
SwGenre::Jazz                      (no match anywhere → SwGenre::Other)
```

Shape of the module (names are a proposal; the builder may adjust):

```rust
pub enum SwGenre { Christmas, Kids, Religious, /* … */ NewsTalk, Other }
// declared in priority order, so `SwGenre::ALL` iterates in priority order.

impl SwGenre {
    pub const ALL: [SwGenre; 20];
    pub fn id(self) -> &'static str;           // "jazz": stored in the DB, never shown
    pub fn from_id(id: &str) -> Option<Self>;  // None for unknown ids → treated as automatic
    pub fn name(self) -> String;               // translated, via i18n()
}

pub fn split_tags(tags: &str) -> Vec<String>;  // split on , ; | / + · trim · lowercase · drop empty
pub fn genre_for_tags(tags: &str) -> SwGenre;  // the priority rule above
pub fn explain(tags: &str) -> Vec<(String, Vec<SwGenre>)>; // optional: tag → categories it matches (tests, debugging)
```

- **Rules as data.** One table, `&[(SwGenre, &[&str])]`, of regex fragments
  per category, copied from the table in 4a. At first use each category's
  fragments are joined into one regex,
  `(?:^|[^\p{L}])(?:frag1|frag2|…)(?:$|[^\p{L}])`, and the 19 compiled
  regexes are kept in a `LazyLock` (or `OnceLock`, depending on the project's
  minimum Rust version). Compiled once per run, not per station.
- **Whole words only.** The `[^\p{L}]` borders are what make `ska` not match
  `alaska` and `pop` not match `popular`, while `k-pop` and `pop rock` still
  match. Only syntax that behaves the same in JS and Rust is used (no `\w`,
  no lookaround), so the prototype's results carry over.
- **Matching is per tag, never across tags.** `news` in one tag and `rock` in
  another both match; priority then decides. A phrase such as
  `classic rock` is matched inside one tag.
- **Cost.** At most 19 small regex checks per tag, stopping at the first
  matching category. `SwStation` caches its effective genre and recomputes
  it only when its metadata changes (4b), so the Favorites page never
  re-runs the rules on scroll.
- **What it deliberately doesn't do:** no network, no learning from data, no
  per-user state, no reading of the station name. The same tags always give
  the same category, which makes the behaviour easy to explain and to test.
- **Where it is called from:** `SwStation` (the `genre` property, 4b), the
  station dialog (to label "Automatic (Jazz)", 4c), and the Favorites page
  (via the station's `genre`, 4d).

**4b. Storing the user's choice**
- Migration `<timestamp>_station_genre`: `ALTER TABLE library ADD COLUMN genre
  TEXT;` (`NULL` = automatic). `down.sql` rebuilds the table without the
  column, following the pattern of the earlier migrations.
- `schema.rs`: `genre -> Nullable<Text>`. `StationEntry` gets
  `pub genre: Option<String>`. `for_station` fills it from the station.
- `SwStation` gets a `genre-override` property (`Option<String>` id, or a
  string where empty means automatic, as fits the GObject property) and a
  read-only, notifying `genre` property (the effective category id: override
  if set and valid, otherwise computed from `metadata.tags`). `genre`
  re-notifies when `metadata` or `genre-override` changes.
- An unknown id in the database (e.g. after a downgrade and upgrade) is
  treated as automatic. It is not an error.
- New `SwLibrary::set_station_genre(&station, Option<SwGenre>)`: looks up the
  library's instance by UUID (`model().station(uuid)`), sets its override and
  writes the row with `queries::update_station`. This works whether the
  caller holds the library instance or a search instance.
- `SwLibrary` constructor: load `entry.genre` into the station's override.
  `update_data` keeps working unchanged because `for_station` now carries the
  override. A unit or integration test must show that an override survives
  `update_station`.

**4c. Changing the category in the station dialog**
- New `AdwComboRow` "Genre", placed with the other station-info rows (exact
  spot is the builder's call). Shown only when the station is a favorite (the
  same check that shows "Remove From Favorites").
- Items: first "Automatic (*computed name*)", e.g. "Automatic (Jazz)", then
  every category including "Other", in the table's order.
- The row's starting value comes from the library's instance of the station
  (looked up by UUID), not from the dialog's instance, which may be a search
  result without the override.
- Choosing an item calls `set_station_genre`. "Automatic" clears the override.
  The Favorites page moves the station to its new section straight away.

**4d. The Favorites page**
```
┌ Favorites ──────────────────────────────── ☰ ┐
│ Chillout & Lounge  3                          │
│ ┌────────┐ ┌────────┐ ┌────────┐              │
│ │ card   │ │ card   │ │ card   │              │
│ └────────┘ └────────┘ └────────┘              │
│ Jazz  5                                       │
│ ┌────────┐ ┌────────┐ ┌────────┐              │
│ │ card   │ │ card   │ │ card   │              │
│ └────────┘ └────────┘ └────────┘              │
│ ┌────────┐ ┌────────┐                         │
│ │ card   │ │ card   │                         │
│ └────────┘ └────────┘                         │
│ …                                             │
│ Other  12                                     │
│ …                                             │
└───────────────────────────────────────────────┘
```
- Inside the existing `GtkScrolledWindow` and `AdwClampScrollable`, replace
  the single grid with a vertical box of sections. Each section is a header
  (category name in a heading style, e.g. `title-4`, with the station count
  dimmed) followed by the station cards for that category.
- *My call, builder to confirm:* each section's cards are a `GtkFlowBox`
  bound with `bind_model` to a `FilterListModel` over the existing
  `SortListModel`, filtering on the station's `genre`. Settings mirror today's
  grid: up to 3 per line, minimum 1, homogeneous, and the `station-grid`
  styling. A flow box isn't virtualised, which is fine for Favorites
  (hundreds of stations, not tens of thousands). Several `GtkGridView`s in one
  scrolled box are not recommended: each grid wants its own scrolling.
  Builder may choose a different structure if it keeps the cards and the
  layout above.
- Clicking or activating a card opens the station dialog, as today.
- Section order: alphabetical by translated name, with "Other" always last.
  *My call:* alphabetical is easier to scan than the priority order.
- Sections with no stations are hidden. The header count updates as stations
  are added, removed or re-categorised.
- The existing Sorting menu (Name, Language, …) orders the cards *within*
  each section. No new menu items.
- Re-filtering: a filter list model doesn't watch item properties, so when a
  station's `genre` changes (override set or metadata refreshed), the
  affected filters must be told (`Filter::changed`) or the station must be
  re-emitted. Builder picks the mechanism.
- Empty state ("Welcome to Shortwave" with "Add New Stations") is unchanged.

**4e. How many sections this produces** (prototype results)

Measured with the page `wip/genre-analysis/genre-prototype.html`, using the
rules in 4a on the 2026-12-06 snapshot. For each size, 1,000 pretend libraries
were drawn. "Popular" picks stations in proportion to their votes (people save
well-known stations); "random" picks any station.

- **The whole catalogue uses all 19 categories plus "Other" = 20 possible
  sections.** The categories are very uneven: Pop (4,346), News & Talk
  (3,693) and Rock (3,558) are large; Kids (159), Christmas (315), Blues
  (255) and Reggae (277) are each under 0.5% of stations.
- **56% of the catalogue lands in "Other"** (26% untagged, 30% only place or
  filler tags). For stations people are likelier to save it is lower: 36%
  when stations are picked by votes (24% of the 2,000 most-voted stations have
  no tags at all).

| Favorites | Who saves | Sections (avg) | Range (10th–90th) | Sections with only 1–2 stations | In Other |
|---|---|---|---|---|---|
| 10 | popular | 6.0 | 4–8 | 5.0 | 36% |
| 25 | popular | 9.8 | 8–12 | 7.0 | 36% |
| 50 | popular | 12.9 | 11–15 | 7.0 | 36% |
| 100 | popular | 15.6 | 14–17 | 5.8 | 36% |
| 250 | popular | 18.1 | 17–19 | 3.8 | 36% |
| 500 | popular | 19.2 | 18–20 | 2.3 | 36% |
| 10 | random | 4.8 | 3–7 | 3.7 | 56% |
| 50 | random | 11.8 | 10–14 | 7.7 | 56% |
| 500 | random | 19.2 | 18–20 | 3.1 | 56% |

What this means for the design:
- A person with 50 favorites sees about **13 sections, of which about 7 hold
  only one or two stations.** With 100 favorites it is about 16 sections, 6 of
  them tiny. Only from about 250 favorites do most sections hold several
  stations. The feature helps most exactly for the "100+ favorites" users it
  was asked for, and is more cluttered below ~50.
- "Other" is the largest section for most people (about a third of popular
  stations). That is the reason the per-station "Change genre" choice is
  part of the design rather than optional.
- The 20-section ceiling is not a problem in itself; the near-empty
  sections are. See "Open decision" below.

**Open decision (needs the user):** sections with one or two stations are
noise. Options, with my pick first:
1. *Keep one section per genre, ordered largest first with "Other" last.*
   Predictable, nothing hidden; big sections come to the top, tiny ones sit
   below. (Replaces the alphabetical order in 4d.)
2. *Keep alphabetical order* (as 4d says now).
3. *Fold sections with 1–2 stations into a single "More genres" section*
   that still shows each station's genre. Fewer headers, but a "Blues"
   station hides under a different name.

Until this is decided, 4d's alphabetical order stands.

## Verification
- `cargo clippy --locked && cargo test --locked`, with no new warnings
  compared to `main`.
- Unit tests: the genre table above. The override survives
  `update_station`. An unknown stored id counts as automatic.
- Migration test: an existing database (made with the current schema)
  upgrades with every row intact and `genre` NULL.
- In the running app (Windows build), check and report each:
  - Every user-visible "Library" now reads "Favorites".
  - The heart is red for a favorite in light and dark themes, and outlined
    otherwise.
  - Heart click on a favorite → dialog. Cancel keeps it, Remove removes it.
    The station dialog's Remove asks too. The local-station wording appears
    for a local station.
  - Favorites shows sections. Changing a station's genre moves it, the change
    survives a restart, and "Automatic" moves it back.
  - Sorting still works inside sections.

## Left to the builder
- Exact red shade and CSS, as long as it is clearly red in both themes.
- Where the Genre row sits in the station dialog.
- The section widget structure, within the constraints in 4d.
- How `genre` changes trigger re-filtering.
- Tuning individual tag patterns against the snapshot, within the rules in 4a.
- The form of the GObject property for the override.
- CHANGELOG wording (`### Added` for genre sections; `### Changed` for the
  rename, heart and confirmation).
