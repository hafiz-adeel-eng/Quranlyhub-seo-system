# QuranlyHub.com — Complete Site Data Export

Exported from the live WordPress site (quranlyhub.com) on **2026-10-01**, directly from the database via the Novamira MCP adapter. This is a read-only snapshot of everything on the site at export time — it is not auto-synced, so re-export if the site changes.

## Files

### `posts_content.json`
All 233 published posts and pages (165 posts + 68 pages). Each entry:

```json
{
  "id": 1050,
  "type": "post",
  "status": "publish",
  "title": "Online Quran Classes in Sweden: Tajweed, Hifz & Tafseer for Every Age",
  "slug": "online-quran-classes-sweden",
  "url": "https://quranlyhub.com/online-quran-classes-sweden/",
  "date": "...",
  "modified": "...",
  "content": "<!-- wp:paragraph -->...",
  "focus_keyword": "online quran classes in sweden, online quran academy sweden, ...",
  "seo_title": "Rank Math SEO title tag",
  "seo_description": "Rank Math meta description",
  "categories": ["Locations"],
  "is_elementor": false
}
```

`content` is raw Gutenberg block markup (`post_content`) for classic posts. For entries where `is_elementor` is `true`, `content` is empty — the real page content for those lives in `elementor_data.json` instead (see below).

### `elementor_data.json`
The 58 pages/posts built with the Elementor page builder (homepage, hub pages, older city pages, etc.) don't store their content in `post_content` — Elementor stores it as nested JSON in a separate `_elementor_data` postmeta field. Each entry:

```json
{
  "id": 280,
  "title": "Home",
  "slug": "home",
  "elementor_data": "[{\"id\":\"...\",\"elType\":\"container\",\"elements\":[...]}]"
}
```

`elementor_data` is itself a JSON string (not pre-parsed) — `JSON.parse()` it to get the actual element tree (containers/widgets with `elType`, `widgetType`, `settings`, nested `elements`).

### `sandbox_code.json`
50 custom PHP files and HTML content snippets that run on the site outside of post content — the site's custom navigation/footer, schema markup generators, accessibility fixes, security headers, performance tweaks, and a few page builders for specific content types. Each key is the filename, each value is the raw file content.

Notable files:
- `quranlyhub-navigation.php` — sitewide header/footer markup, nav dropdown logic, footer schema hooks
- `qh-*.php` — individual feature plugins (schema, accessibility, security headers, performance, etc.)
- `*-content.html` — standalone HTML fragments used by some pages
- `site-inventory.json`, `site-inventory2.json` — prior manually-compiled site inventories

## Using this with another LLM

- **Keyword/SEO work**: `posts_content.json`'s `focus_keyword`, `seo_title`, `seo_description` fields plus `content` give everything needed to audit or extend on-page SEO without re-scraping the live site.
- **Content edits**: edits made to this export are **not live** — they only take effect if pushed back into WordPress (via the Novamira MCP adapter, the REST API, or direct DB access). This export is a snapshot for reading/analysis, not a live sync.
- **Elementor pages**: don't try to pattern-match HTML in `elementor_data` — parse the JSON and walk the element tree. Settings like `object-fit`, `height`, `min_height` etc. live under each widget's `settings` object.

## What's NOT included

- Media library files (images) — only their URLs, where referenced in content
- Draft/unpublished/trashed posts
- Comments
- User accounts
- Plugin/theme files outside the custom sandbox directory
- `.bak-*` backup copies of sandbox files (only the current live version of each file is included)
