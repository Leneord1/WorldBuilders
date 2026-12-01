# Aethelgard Studio — Windows Desktop Worldbuilding Design & Architecture

A local-first Windows worldbuilding application designed for **Windows 10 and Windows 11**, prioritizing **single-screen focus** with **optional multi-monitor pop-out windows**, high-resolution interactive maps, relational lore articles, POV storylines, and custom calendars/timelines.

---

## 1. Product Concept & Core Modules

* **Local-First Windows Experience:** Runs natively on Windows 10 and 11 with local disk storage, instant search, and full user ownership of project folders and snapshots—no required cloud account or browser lag.
* **Interactive Atlas & Map Pins:** Load high-resolution maps (`PNG`, `TIFF`, `WebP`) with smooth pan/zoom, normalized pin and territory coordinates, and nested sub-maps (`world -> continent -> city -> district`).
* **Relational Lore Wiki & Entity Graph:** Structured articles (`character`, `faction`, `location`, `item`, `magic`, `culture`) with live cross-references, relationship edges, and full-text search (`FTS5`).
* **Storylines, Arcs & Custom Timelines:** Multi-track storylines with POV/entity filtering and custom calendars supporting custom months, weekdays, eras, and leap rules.
* **Spoiler & Visibility Layers:** Assign visibility ranks (e.g., *Creator Only*, *Arc/Act Reveals*, *Public/Player View*) to control what is shown or exported.

---

## 2. Single-Screen First Layout & Optional Multi-Screen Support

### Single-Screen Ergonomics
* **Full-Viewport Canvas Default:** Maps, lore indexes, timelines, and storyline boards occupy the main viewport without permanent clutter.
* **Right Slide-Over Drawer (`35%–40%` width):** Opens on selection (pin, article, timeline event, or beat card), can be resized or pinned, and dismisses quickly with `Esc` or `Ctrl+\`.
* **Quick-Jump Command Palette (`Ctrl+K`):** Fast cross-entity search and navigation without keeping extra sidebars open.

### Optional Multi-Monitor Support
* **Pop-Out Tabs/Views (`Ctrl+Shift+P` or context menu):** Tear any map, article, timeline, or beat editor into a standalone secondary window for a second screen, and dock it back or close it cleanly.
* **Monitor-Aware Layout Presets:** Restore multi-monitor layouts only when multiple displays are present; fall back seamlessly to single-screen tabs when undocked or on a single monitor.

### View Sketches

#### Shared Shell
```text
+-----------------------------------------------------------------------+
| [Atlas] [Lore] [Timelines] [Storylines]   <Search / Ctrl+K>   [V:GM] |
+----+--------------------------------------------------+---------------+
|    |                                                  |               |
| A  |                                                  |               |
| L  |                                                  |               |
| T  |               PRIMARY WORKSPACE                  |  SLIDE-OVER   |
| L  |             (Full Viewport by Default)           |    DRAWER     |
| R  |                                                  |  (35%-40% W,  |
| S  |                                                  |   Dismissible) |
|    |                                                  |               |
+----+--------------------------------------------------+---------------+
| Status: Solis_Campaign.world | Local SQLite (WAL) | Zoom: 100% | Pop-Out |
+-----------------------------------------------------------------------+
```

#### Atlas View
```text
+-----------------------------------------------------------------------+
| [Atlas*] [Lore] [Timelines] [Storylines]  <Ctrl+K>             [V:GM] |
+----+--------------------------------------------------+---------------+
| A  | [Map: Valenreach v] [Pins: On] [Regions: On]     | PIN: Oakhaven |
| L  |                                                  | Type: City    |
| T  |          * (Oakhaven)                            | Vis:  [Act 1 v]|
| L  |                \                                 |               |
| R  |                 === [Ironhold]                   | Summary:      |
| S  |                      /                           | Border trade  |
|    |       ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ (Sea of Glass)       | hub...        |
|    |                                                  |               |
|    | [Breadcrumb: World > Valenreach]    [- 100% +]   | [Open Lore]   |
|    |                                                  | [Zoom Sub-Map]|
+----+--------------------------------------------------+---------------+
```

#### Lore Wiki View
```text
+-----------------------------------------------------------------------+
| [Atlas] [Lore*] [Timelines] [Storylines]  <Ctrl+K>             [V:GM] |
+----+--------------------------------------------------+---------------+
| A  | Filter: [All v] [Character] [Faction] [Location] | EDIT: Lyra    |
| L  | Sort:   [Updated v]   [+ New Article]            | Cat: Char     |
| T  |                                                  | Vis: [Creator]|
| L  | +--------------------+  +--------------------+   |               |
| R  | | Lyra Vance         |  | Ashen Pact         |   | Attributes:   |
| S  | | Character * Act 1  |  | Faction * Public   |   | Role: Scout   |
|    | | "Former royal..."  |  | "Shadow guild..."  |   | Home: Oakhaven|
|    | +--------------------+  +--------------------+   |               |
|    | +--------------------+  +--------------------+   | Body:         |
|    | | Sunspire Keep      |  | Whispering Blade   |   | Lyra left...  |
|    | | Location * GM Only |  | Item * Act 2       |   |               |
|    | +--------------------+  +--------------------+   | Backlinks (3) |
+----+--------------------------------------------------+---------------+
```

#### Timelines View
```text
+-----------------------------------------------------------------------+
| [Atlas] [Lore] [Timelines*] [Storylines]  <Ctrl+K>             [V:GM] |
+----+--------------------------------------------------+---------------+
| A  | Calendar: [Imperial AE v]  Track: [All Arcs v]   | 14 Frostmoon  |
| L  | Era Filter: [All Eras v]        [+ Add Event]    | 312 AE        |
| T  |                                                  | Vis: [Act 1]  |
| L  | -- 300 AE -- The Quiet Years                     |               |
| R  |   o 12 Emberday (304 AE) -- Pact Signed          | Siege of      |
| S  |   |                                              | Oakhaven      |
|    | -- 312 AE -- The Frost War                       |               |
|    |   * 14 Frostmoon (312 AE) -- Siege of Oakhaven*  | Details:      |
|    |   |                                              | Faction forces|
|    |   o 29 Frostmoon (312 AE) -- Treaty at Dusk    | cut the pass..|
|    |                                                  |               |
|    |                                                  | [Jump to Pin] |
+----+--------------------------------------------------+---------------+
```

#### Storylines View (POV & Timeline Filtering)
```text
+-----------------------------------------------------------------------+
| [Atlas] [Lore] [Timelines] [Storylines*]  <Ctrl+K>             [V:GM] |
+----+--------------------------------------------------+---------------+
| A  | Timeline: [Imperial AE v]  POV: [All / Lyra v]   | BEAT EDITOR   |
| L  | View: [Chronological Lanes v]  [+ New Storyline] | Arc: Frost War|
| T  |                                                  | POV: Lyra     |
| L  | === LYRA VANCE (Arc: The Frost War) ============ | Date: 14      |
| R  | [1. Departure]---->[2. Ambush*]---->[3. Treaty]  |  Frostmoon    |
| S  |   02 Frostmoon      14 Frostmoon     29 Frostmoon|  312 AE       |
|    |   @ Oakhaven        @ Ironhold       @ Oakhaven  | Vis: [Act 1 v]|
|    |                     ! Gap: 12 days   (Linked)    |               |
|    |                                                  | Cast & Props: |
|    | === MARCUS VANE (Arc: Court Intrigue) ========== | @Lyra (POV)   |
|    | [1. Summons]----------->[2. Betrayal]            | @Ironhold     |
|    |   05 Frostmoon           14 Frostmoon            |               |
|    |                          ^ Concurrent w/ Lyra #2 | Notes:        |
|    |                                                  | Scouts spot   |
|    | [Continuity Check: 1 travel gap flagged]         | banners...    |
+----+--------------------------------------------------+---------------+
| Status: Solis_Campaign.world | Active Beats: 5 | Filter: 312 AE       |
+-----------------------------------------------------------------------+
```

---

## 3. WPF vs. WinUI 3 Comparison

| Dimension | WPF (.NET 8 / .NET 9) | WinUI 3 (Windows App SDK) |
| :--- | :--- | :--- |
| **Windows 10 + 11 Compatibility** | Predictable and battle-tested across Windows 10 and 11 with mature `PerMonitorV2` DPI support. | Supports Windows 10 and 11 via Windows App SDK, though certain visual features and older Windows 10 builds need careful testing. |
| **Single-Screen & Dense UI Ergonomics** | Strongest fit for dense forms, side-by-side panels, rich editors, and classic desktop keyboard/menu workflows. | Cleaner modern controls (`NavigationView`, `TabView`) and composition animations, with occasional extra styling for dense forms. |
| **Maps & Canvas Rendering** | Pairs cleanly with **SkiaSharp** or **Direct2D** controls inside standard windows; needs careful async/virtualization for large canvases. | Built on modern composition/rendering with lower memory overhead in benchmarks; also pairs with SkiaSharp. |
| **Optional Pop-Out Windows** | Mature `Window` management, screen bounds tracking, and third-party layout/docking options. | Secondary `Window` / `AppWindow` instances on the UI thread (`DispatcherQueue`), including `CompactOverlay`, with multi-window edge cases to test. |
| **Tooling & Maturity** | Long-established XAML tooling, deep ecosystem, and rock-solid stability. | Fast-moving SDK with modern Fluent polish and occasional platform rough edges. |

* **WPF (.NET 8/9)** is recommended when **Windows 10 + 11 reliability, fast iteration, dense single-screen editing, and straightforward pop-out windows** are top priorities.
* **WinUI 3** is recommended when **Windows 11-forward Fluent aesthetics, modern composition/tab controls, and lower memory/composition overhead** are top priorities and you test target Windows 10 builds thoroughly.

---

## 4. SQLite Schema, FTS5 Triggers, Migrations & Project Folder Layout

### Core Schema (`PRAGMA foreign_keys = ON;`)

```sql
PRAGMA foreign_keys = ON;

-- 1. Visibility / Spoiler Layers
CREATE TABLE visibility_levels (
    id              INTEGER PRIMARY KEY,
    code            TEXT NOT NULL UNIQUE,
    name            TEXT NOT NULL,
    rank            INTEGER NOT NULL DEFAULT 0,
    description     TEXT
);

CREATE TABLE visibility_assignments (
    id                  INTEGER PRIMARY KEY,
    visibility_level_id INTEGER NOT NULL REFERENCES visibility_levels(id) ON DELETE RESTRICT,
    target_type         TEXT NOT NULL CHECK (target_type IN (
                            'map', 'map_pin', 'lore_article', 'storyline', 'timeline_event'
                        )),
    target_id           INTEGER NOT NULL,
    notes               TEXT,
    UNIQUE (target_type, target_id, visibility_level_id)
);

CREATE INDEX idx_visibility_target ON visibility_assignments(target_type, target_id);

-- 2. Maps, Nested Sub-Maps, Pins & Regions
CREATE TABLE maps (
    id                  INTEGER PRIMARY KEY,
    parent_map_id       INTEGER REFERENCES maps(id) ON DELETE SET NULL,
    title               TEXT NOT NULL,
    slug                TEXT NOT NULL UNIQUE,
    image_rel_path      TEXT NOT NULL,
    width_px            INTEGER NOT NULL CHECK (width_px > 0),
    height_px           INTEGER NOT NULL CHECK (height_px > 0),
    scale_unit          TEXT,
    units_per_pixel     REAL,
    sort_order          INTEGER NOT NULL DEFAULT 0,
    created_at          TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now')),
    updated_at          TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now'))
);

CREATE TABLE map_pins (
    id                  INTEGER PRIMARY KEY,
    map_id              INTEGER NOT NULL REFERENCES maps(id) ON DELETE CASCADE,
    linked_article_id   INTEGER REFERENCES lore_articles(id) ON DELETE SET NULL,
    child_map_id        INTEGER REFERENCES maps(id) ON DELETE SET NULL,
    title               TEXT NOT NULL,
    pin_type            TEXT NOT NULL DEFAULT 'landmark',
    x_norm              REAL NOT NULL CHECK (x_norm >= 0.0 AND x_norm <= 1.0),
    y_norm              REAL NOT NULL CHECK (y_norm >= 0.0 AND y_norm <= 1.0),
    icon_key            TEXT NOT NULL DEFAULT 'pin_default',
    color_hex           TEXT NOT NULL DEFAULT '#D97706',
    summary             TEXT,
    created_at          TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now')),
    updated_at          TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now'))
);

CREATE INDEX idx_pins_map ON map_pins(map_id);
CREATE INDEX idx_pins_article ON map_pins(linked_article_id);

CREATE TABLE map_regions (
    id                  INTEGER PRIMARY KEY,
    map_id              INTEGER NOT NULL REFERENCES maps(id) ON DELETE CASCADE,
    linked_article_id   INTEGER REFERENCES lore_articles(id) ON DELETE SET NULL,
    name                TEXT NOT NULL,
    fill_color_hex      TEXT NOT NULL DEFAULT '#3B82F633',
    stroke_color_hex    TEXT NOT NULL DEFAULT '#2563EB',
    vertices_json       TEXT NOT NULL
);

CREATE INDEX idx_regions_map ON map_regions(map_id);

-- 3. Lore Articles, Relationships & FTS5
CREATE TABLE lore_articles (
    id                  INTEGER PRIMARY KEY,
    title               TEXT NOT NULL,
    slug                TEXT NOT NULL UNIQUE,
    category            TEXT NOT NULL,
    subtitle            TEXT,
    summary             TEXT,
    body_markdown       TEXT NOT NULL DEFAULT '',
    attributes_json     TEXT NOT NULL DEFAULT '{}',
    portrait_rel_path   TEXT,
    created_at          TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now')),
    updated_at          TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now'))
);

CREATE INDEX idx_articles_category ON lore_articles(category);
CREATE INDEX idx_articles_title ON lore_articles(title);

CREATE TABLE entity_relationships (
    id                  INTEGER PRIMARY KEY,
    source_article_id   INTEGER NOT NULL REFERENCES lore_articles(id) ON DELETE CASCADE,
    target_article_id   INTEGER NOT NULL REFERENCES lore_articles(id) ON DELETE CASCADE,
    relation_type       TEXT NOT NULL,
    label               TEXT,
    notes               TEXT,
    CHECK (source_article_id <> target_article_id)
);

CREATE INDEX idx_rel_source ON entity_relationships(source_article_id);
CREATE INDEX idx_rel_target ON entity_relationships(target_article_id);

CREATE VIRTUAL TABLE lore_articles_fts USING fts5(
    title,
    subtitle,
    summary,
    body_markdown,
    content='lore_articles',
    content_rowid='id'
);

-- 4. Custom Calendars, Timelines & Storylines
CREATE TABLE calendars (
    id                  INTEGER PRIMARY KEY,
    name                TEXT NOT NULL UNIQUE,
    months_json         TEXT NOT NULL,
    weekdays_json       TEXT NOT NULL,
    eras_json           TEXT NOT NULL DEFAULT '[]',
    epoch_label         TEXT
);

CREATE TABLE timelines (
    id                  INTEGER PRIMARY KEY,
    calendar_id         INTEGER NOT NULL REFERENCES calendars(id) ON DELETE RESTRICT,
    name                TEXT NOT NULL,
    description         TEXT
);

CREATE TABLE timeline_events (
    id                  INTEGER PRIMARY KEY,
    timeline_id         INTEGER NOT NULL REFERENCES timelines(id) ON DELETE CASCADE,
    title               TEXT NOT NULL,
    display_date        TEXT NOT NULL,
    sort_order          INTEGER NOT NULL,
    end_sort_order      INTEGER,
    summary             TEXT,
    details_markdown    TEXT NOT NULL DEFAULT '',
    primary_article_id  INTEGER REFERENCES lore_articles(id) ON DELETE SET NULL,
    primary_pin_id      INTEGER REFERENCES map_pins(id) ON DELETE SET NULL
);

CREATE INDEX idx_events_timeline_sort ON timeline_events(timeline_id, sort_order);

CREATE TABLE storylines (
    id                  INTEGER PRIMARY KEY,
    timeline_id         INTEGER REFERENCES timelines(id) ON DELETE SET NULL,
    title               TEXT NOT NULL,
    pov_article_id      INTEGER REFERENCES lore_articles(id) ON DELETE SET NULL,
    status              TEXT NOT NULL DEFAULT 'planned',
    color_hex           TEXT NOT NULL DEFAULT '#10B981',
    summary             TEXT
);

CREATE TABLE storyline_beats (
    id                  INTEGER PRIMARY KEY,
    storyline_id        INTEGER NOT NULL REFERENCES storylines(id) ON DELETE CASCADE,
    timeline_event_id   INTEGER REFERENCES timeline_events(id) ON DELETE SET NULL,
    beat_order          INTEGER NOT NULL,
    title               TEXT NOT NULL,
    notes_markdown      TEXT NOT NULL DEFAULT ''
);

CREATE INDEX idx_beats_storyline ON storyline_beats(storyline_id, beat_order);

CREATE TABLE beat_entity_links (
    beat_id             INTEGER NOT NULL REFERENCES storyline_beats(id) ON DELETE CASCADE,
    article_id          INTEGER NOT NULL REFERENCES lore_articles(id) ON DELETE CASCADE,
    role                TEXT,
    PRIMARY KEY (beat_id, article_id)
);
```

### FTS5 Synchronization Triggers & Filtered Query

```sql
CREATE TRIGGER trg_lore_articles_ai AFTER INSERT ON lore_articles BEGIN
    INSERT INTO lore_articles_fts(rowid, title, subtitle, summary, body_markdown)
    VALUES (new.id, new.title, new.subtitle, new.summary, new.body_markdown);
END;

CREATE TRIGGER trg_lore_articles_ad AFTER DELETE ON lore_articles BEGIN
    INSERT INTO lore_articles_fts(lore_articles_fts, rowid, title, subtitle, summary, body_markdown)
    VALUES ('delete', old.id, old.title, old.subtitle, old.summary, old.body_markdown);
END;

CREATE TRIGGER trg_lore_articles_au AFTER UPDATE ON lore_articles BEGIN
    INSERT INTO lore_articles_fts(lore_articles_fts, rowid, title, subtitle, summary, body_markdown)
    VALUES ('delete', old.id, old.title, old.subtitle, old.summary, old.body_markdown);

    INSERT INTO lore_articles_fts(rowid, title, subtitle, summary, body_markdown)
    VALUES (new.id, new.title, new.subtitle, new.summary, new.body_markdown);
END;

-- Visibility-filtered FTS5 search
SELECT
    a.id,
    a.title,
    a.category,
    a.summary,
    snippet(lore_articles_fts, 3, '[', ']', '...', 12) AS match_excerpt,
    bm25(lore_articles_fts) AS rank_score
FROM lore_articles_fts
JOIN lore_articles a ON a.id = lore_articles_fts.rowid
WHERE lore_articles_fts MATCH :fts_query
  AND NOT EXISTS (
      SELECT 1
      FROM visibility_assignments va
      JOIN visibility_levels vl ON vl.id = va.visibility_level_id
      WHERE va.target_type = 'lore_article'
        AND va.target_id = a.id
        AND vl.rank > :max_allowed_rank
  )
ORDER BY rank_score
LIMIT 50;
```

### Schema Migration Workflow
1. Open the database with `PRAGMA foreign_keys = ON;` and `PRAGMA journal_mode = WAL;`, then read `PRAGMA user_version;`.
2. When `user_version < targetVersion`, save a pre-migration snapshot in `snapshots/`.
3. Execute ordered migration scripts (`001_init.sql`, `002_...sql`) inside a transaction and update `PRAGMA user_version = <new_version>;`.
4. Rebuild FTS5 (`INSERT INTO lore_articles_fts(lore_articles_fts) VALUES('rebuild');`) if FTS columns or tokenizers change.
5. Reject writes with a clear prompt if `user_version > AppSupportedSchemaVersion`.

### Local Windows Project Folder Layout
```text
Solis_Campaign/
├── world.json                  # Project metadata, schema version, defaults
├── world.sqlite                # Primary relational DB + FTS5 index (WAL mode)
├── world.sqlite-wal            # Active WAL log (while open)
├── world.sqlite-shm            # Shared-memory index (while open)
├── media/
│   ├── maps/                   # Raster maps & sub-maps (relative paths in DB)
│   ├── portraits/              # Character, faction, and item artwork
│   └── tiles/                  # Optional pre-sliced zoom tiles
├── exports/                    # Generated Markdown, HTML, JSON, or handouts
└── snapshots/                  # Automated & pre-migration backups
```
Store per-machine/per-monitor window coordinates in `%LocalAppData%\<AppName>\window-layouts.json` rather than inside the project directory.

---

## 5. Custom Calendar Modeling & `sort_order` Math

Store every event's canonical ordering key (`sort_order`) as an integer day offset (`epoch_day`) relative to **Day `0` = Month 1, Day 1 of Astronomical Year `0`**, and project eras, month names, and leap rules dynamically.

### Calendar Definition Example
```json
{
  "epoch_label": "Founding of Solis",
  "has_year_zero": false,
  "months": [
    { "index": 1, "name": "Deepfrost", "days": 30 },
    { "index": 2, "name": "Thawmarch", "days": 30 },
    { "index": 3, "name": "Suncrest",  "days": 31 },
    { "index": 4, "name": "Emberfall", "days": 30 }
  ],
  "leap_rules": [
    { "every_n_years": 4,   "offset": 0, "month_index": 2, "day_delta": 1 },
    { "every_n_years": 100, "offset": 0, "month_index": 2, "day_delta": -1 }
  ],
  "weekdays": ["Solday", "Moonday", "Ashday", "Windday", "Starday"],
  "eras": [
    {
      "code": "BE",
      "name": "Before Empire",
      "start_astro_year": null,
      "end_astro_year": -1,
      "direction": "descending",
      "display_year_offset": 0
    },
    {
      "code": "AE",
      "name": "Age of Empire",
      "start_astro_year": 0,
      "end_astro_year": 419,
      "direction": "ascending",
      "display_year_offset": 1
    },
    {
      "code": "NR",
      "name": "New Reckoning",
      "start_astro_year": 420,
      "end_astro_year": null,
      "direction": "ascending",
      "display_year_offset": -419
    }
  ]
}
```

### Bidirectional Conversion Rules
* **Custom Date $\rightarrow$ `epoch_day` (`sort_order`):**
  1. Convert `(era_code, era_year)` into continuous `astro_year` (`..., -2, -1, 0, 1, 2, ...`).
  2. Sum days from prior years using base year length $B$ plus leap occurrences:
     $$\text{leaps}(Y) = \left\lfloor \frac{Y - 1 - r}{N} \right\rfloor - \left\lfloor \frac{-1 - r}{N} \right\rfloor$$
     multiplied by each rule's `day_delta` (and mirrored for negative `astro_year` values).
  3. Add days from prior months in the target year (including any leap `day_delta` on earlier months of that year), then add `(day - 1)`.
* **`epoch_day` $\rightarrow$ Custom Date:**
  1. Compute weekday index via `((epoch_day % weekday_count) + weekday_count) % weekday_count`.
  2. Estimate `astro_year` from `epoch_day` and average year length, refining until `days_before_year(y) <= epoch_day < days_before_year(y + 1)`.
  3. Walk month lengths to find the month and day of month, then map `astro_year` to the matching era to format `display_date`.