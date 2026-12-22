# Hobart Appliance Care — Standing SEO Guidelines

Yeh client ki permanent guidelines hain (hobartappliancecare.com, WordPress + Elementor + Rank Math,
Novamira MCP se manage hota hai). **Har naya page/content build/edit karne se pehle yeh checklist
zaroor follow karo — bina user ko dobara bataye.** Jab bhi user koi nayi guideline de, usay yahan
add kar dena (is file ko update karna) taake permanently yaad rahe.

## Non-negotiable content rules

1. **Depth se analyze karo, short-cut mat lo.** Har page 4-5 generic chhote paragraphs se nahi
   banta — real depth chahiye: actual repair/technical knowledge, real local entities, real
   competitor-informed gaps. "Quick answer + 5 short H2" template har appliance pe copy-paste
   karna khud ek galti hai, chahe wording alag ho.
2. **Local market research pehle, likhna baad mein.** Har page ke liye real local signals
   (zip codes, counties, landmarks, service-area nuances) research karo — city-name sirf swap
   karna duplicate content hai. Yeh research WebSearch se ya existing verified data se karo,
   kabhi invent mat karo.
3. **Competitor & SERP analysis har naye keyword/niche se pehle.** Jo bhi naya page/category
   banani ho, pehle check karo Google pe us query ke top results kya cover karte hain, kaunse
   entities/subtopics missing hain, aur kya yeh genuinely winnable gap hai — bina pooche, yeh
   khud se karna hai, user se baar-baar nahi poochna.
4. **AEO (Answer Engine Optimization) + GEO (Generative Engine Optimization) har page pe.**
   - Content ko directly-quotable answer format mein likho (scannable definition + steps) taake
     AI Overviews/featured snippets/voice assistants usay cite kar sakein.
   - FAQ schema sirf decoration nahi — real, specific, searcher-matching questions hon.
   - Entities aur unke attributes explicitly nikal kar content mein cover karo (semantic SEO).
5. **Semantic SEO / topical authority:** business ki entities nikalo, har entity ke attributes
   nikalo, phir unhe genuine value ke sath cover karo — isi se topical authority banti hai.
   Templated/thin variation pages se bachna hai.
6. **Naya content likhne se pehle plan/map dikhana** (keywords, structure, entities) — user se
   confirm lene ke baad hi likhna, jaisa pehle session mein tay hua tha.
7. **Keyword clustering:** winning / low-competition / money keywords alag karo, phir unhi ko
   meta title, description, H1, H2, FAQ mein explicitly target karo.
8. **Keyword stuffing se bachna** — natural, entity-rich likhna, repeat-keyword-density se nahi.
9. **Thin/duplicate content na banao.** Keyword-variation ke liye alag page mat banao — search
   intent se group karo, cannibalization avoid karo. Agar ek hub page better fit hai (kam
   individual demand wale appliances ke liye), to hub banao, har chhoti cheez ke liye alag page
   zaroori nahi — lekin jo bhi banaye, usay bhi deep/unique banana hai, generic nahi.
10. **Local signals Google ko dena:** geo coordinates, areaServed, NAP consistency, LocalBusiness
    + Service + FAQPage schema har relevant page pe, real business entity se linked.
11. **Business scope discipline:** sirf wahi services target karo jo business actually offer
    karta hai (home appliance repair). HVAC/electrical/plumbing jaise alag trades ke liye content
    mat banao chahe GSC mein unrelated impressions dikhein.
12. **Data honesty:** search volume, keyword difficulty, traffic, ya ranking data kabhi invent
    mat karo. GSC data aur third-party estimates ko clearly alag label karo.
13. **Internal linking:** har naya page hub (service page / blog index / related hub) se
    cross-link hona chahiye — orphan page kabhi na chhorna.
14. **Local contractor rule (user, 2026-12-22):** har city page par likho ke USI shehar ke local
    contractor ghar aa kar visit, diagnose aur repair karte hain, "one call away". City pages par
    "technicians based in / travel from Hobart" ya "not a subcontractor" kabhi mat likho. Lekin us
    shehar mein office ya address ka daawa bhi mat karo: asli NAP (Hobart) footer aur schema mein
    waisa hi rahega. 15 city pages + service-areas par apply ho chuka hai.
15. **Unrelated keywords rule (user, 2026-12-22):** Keyword Planner export mein se sirf apni services
    ke keywords lo. "Mobile repair / mobile appliance repair", AC, HVAC, furnace, water heater, air
    cooler, exhaust fan, TV waghera aur doosri companies ke naam kabhi page par shamil mat karo.
16. **No boxes in city pages (user, 2026-12-22):** Kokomo aur Muncie se tables, coloured "quick" box
    aur navy callbox hata diye; content sada paragraph/bullet list mein hai. Naye city pages par bhi
    boxes/tables mat lagao. (Purana version options `hac_box_backup_1017` / `_1022` mein hai.)

## Process checklist (har content task pe apply karo, bina poochay)

- [ ] Local research kiya? (zip/county/landmarks/competitors)
- [ ] Competitor SERP check kiya is specific keyword/niche ke liye?
- [ ] Entities + attributes nikale, generic boilerplate paragraph reuse nahi kiya?
- [ ] AEO/GEO format (direct-answer, scannable, FAQ schema) use kiya?
- [ ] Depth genuinely sufficient hai ya 4-5 short paragraphs ka template hai?
- [ ] Keyword stuffing se bacha?
- [ ] Thin/duplicate/cannibalizing page to nahi bana rahe?
- [ ] Schema (LocalBusiness/Service/FAQPage) + geo + areaServed add kiya?
- [ ] Internal linking (hub/related/blog-index) wire kiya?
- [ ] Plan user ko dikhaya likhne se pehle (naye major content ke liye)?

## Schema / AI-SEO corrections (from SEO-Skills repo audit, 2026-11-29)

- **FAQPage schema no longer earns Google rich results** (Google retired this May 7, 2026, docs
  pulled June 2026). Keep FAQ schema anyway — it still helps AI engines (ChatGPT, Perplexity,
  Claude) extract Q&A — but never claim or expect a Google rich snippet from it again.
- **HowTo rich results were retired Sept 2023** — don't implement HowTo schema expecting a rich
  result either.
- **Never add AggregateRating/Review schema without real, verified review data** (e.g. actual
  Google Business Profile rating/count). Fabricating stars from testimonials alone is explicitly
  against guidance — this is correctly NOT implemented yet on this site.
- **Every page should have:** a visible "Last updated: [date]" a reader can actually see (not
  just `og:updated_time` in meta, which is invisible to readers and barely helps AI freshness
  signals), and some form of author/reviewer attribution (e.g. "Reviewed by [name/role]") — both
  currently missing across the 6 core service pages as of this audit.
- robots.txt should stay a single `User-agent: *` block (not split per-bot) so AI search-discovery
  bots (`OAI-SearchBot`, `PerplexityBot`, `Claude-SearchBot`) aren't silently blocked from real
  content. **Targeted `Disallow` lines for non-content URL patterns (RSS feeds, internal search)
  inside that same block are fine and were added 2026-12-06** to stop GSC "Crawled – currently not
  indexed" crawl-budget waste — see the robots.txt entry below.

## CRITICAL: `update_post_meta()` corrupts `_elementor_data` on this install (found 2026-12-10)

- **Never call `update_post_meta($id, '_elementor_data', $json)` (or `add_post_meta`) on this
  site.** Elementor registers `_elementor_data` via `register_post_meta()` with
  `sanitize_callback => sanitize_elementor_data`, and that callback mangles the string on write:
  it strips the backslash from `\"`, `\n`, and `\uXXXX` escape sequences inside any inline
  `<script>`/`<style>` HTML-widget content (while leaving `\/` alone), turning valid embedded
  JSON-LD/JS into invalid JSON — the save silently "succeeds" but the stored `_elementor_data`
  becomes unparseable (`json_decode` → syntax error) and the live page keeps serving the last
  good cached render until that cache is cleared, at which point it can start rendering broken/
  truncated content. This happened on 2026-12-10 across 5 of the 6 core service pages (fridge,
  washer, oven, dryer, vacuum) in one edit pass and had to be recovered from each post's most
  recent pre-edit `wp_posts` revision row (`SELECT meta_value FROM wp_postmeta WHERE
  post_id=<revision_id> AND meta_key='_elementor_data'` — revisions keep their own copy, found
  via `SELECT ID FROM wp_posts WHERE post_parent=<id> AND post_type='revision' ORDER BY ID DESC
  LIMIT 1`).
  **Always write `_elementor_data` with a raw, direct query instead:**
  `$wpdb->update($wpdb->postmeta, ['meta_value' => $json], ['post_id' => $id, 'meta_key' =>
  '_elementor_data'])` — this bypasses the meta API's sanitize callback entirely and is the only
  save path confirmed safe on this install. After any such write, immediately re-read the row
  and run `json_decode()` on it to confirm it is still valid JSON before doing anything else
  (cache clearing, declaring the edit live, etc.) — don't just trust that the write succeeded.

## Elementor technical gotcha (discovered 2026-12-03, dishwasher page rewrite)

- **This WordPress install has an external persistent object cache + Elementor's own
  per-post `_elementor_element_cache` postmeta.** Editing `_elementor_data` directly via PHP and
  only deleting `_elementor_css` + `wp_cache_flush()` + LiteSpeed purge is **not enough** —
  newly-added/edited elements can silently disappear from the live render (while still showing
  correctly in the raw `_elementor_data` and even in generated CSS) because the stale per-element
  HTML cache serves old output. **Always also run `delete_post_meta($id,'_elementor_element_cache')`
  and `clean_post_cache($id)`** after any direct `_elementor_data` edit, before declaring it live
  and before verification.
- **Never hand-write `\/` inside a PHP double-quoted string to represent a slash.** PHP has no
  such escape — `\\/ ` literally becomes a backslash character followed by a slash in the string,
  which then shows up as broken `<\/strong>`-style tags in the actual rendered HTML. Just write a
  plain `/`; PHP strings never need it escaped. (This bug shipped once on the dishwasher page's
  "Common Dishwasher Problems" list before being caught and fixed the same session — always scan
  freshly-written editor HTML for literal `\/` before/after confirming a rewrite is live.)

## GSC Coverage / crawl-budget fixes (2026-12-06)

- **Why WordPress keeps generating `/feed/` URLs:** every post, page, category/tag archive, and
  the site root automatically get an RSS feed endpoint (`.../feed/`), plus `/comments/feed/` and
  the OpenSearch template URLs (`/?s={search_term_string}`, `/search/{search_term_string}/`).
  This is core WordPress behavior (`<link rel="alternate" type="application/rss+xml">` in
  `<head>`), not a bug and not something content edits fix. Google correctly does NOT index these
  (shows as "Crawled – currently not indexed" in GSC Index Coverage — 41 pages on 2026-12-06,
  confirmed via Coverage Drilldown export to be 100% `/feed/` + search-template URLs). Not a
  content/ranking problem, but still wastes crawl budget since Googlebot keeps re-fetching them.
- **Fix applied:** added targeted `Disallow` lines to robots.txt (via Rank Math's
  `general.robots_txt_content` setting — `RankMath\Helper::update_all_settings($general, null,
  null)` with the full existing `general` array plus this key set, NOT a raw option overwrite,
  so other Rank Math general settings aren't wiped) inside the existing single `User-agent: *`
  block:
  ```
  Disallow: /feed/
  Disallow: /*/feed/
  Disallow: /comments/feed/
  Disallow: /?s=
  Disallow: /search/
  ```
  This does not block AI search bots from any real content page — feeds/search were never
  citable content. If a future audit flags "robots.txt blocking content," check these lines
  are still scoped to feeds/search only, not expanded.
- **Caching gotcha (same family as the Elementor one below):** after changing Rank Math's virtual
  robots.txt, the plain `/robots.txt` response kept serving the OLD content even after
  `wp_cache_flush()` + `LiteSpeed\Purge::purge_all()` + deleting `wp-content/litespeed/*`. There
  is a THIRD cache layer here beyond WordPress object cache and LiteSpeed's local app cache: a
  **Hostinger edge/CDN cache (`x-hcdn-cache-status` response header, server `hcdn`)** sitting in
  front of LiteSpeed, serving a very long `max-age` (~5.6 days) for root-level static-like URLs
  like `/robots.txt`. It does eventually pick up a LiteSpeed purge, but not instantly — a
  cache-busting query string (`?nocache=<rand>`) proves the origin already has the correct
  content while the edge is still stale, and a plain re-fetch a few seconds later (after
  `purge_all()` + litespeed dir delete) comes back correct with `x-litespeed-cache: miss`. When
  verifying any change that touches a root-level/virtual WordPress endpoint (robots.txt,
  sitemap.xml, etc.), check `x-hcdn-cache-status` too, not just LiteSpeed's own header, and allow
  a few seconds + a retry before concluding a fix didn't take effect.
- **Real 404s found via Rank Math's 404 Monitor** (`wp_rank_math_404_logs` table, ability
  `rank-math/get-404-logs`) on the same date: `oven-making-noise-heres-whats-it-means`,
  `dryer-making-noise-heres-what-it-means`, `same-day-appliance-repair-hobart-2` — all stale/typo
  slug variants of real published posts. Fixed with 301 redirects added via
  `RankMath\Redirections\Redirection::from([...])->save()` (not a raw table insert, so the
  redirections cache table stays in sync). Most of the rest of the 404 log is bot/scanner noise
  (`.well-known/*`, `vendor/phpunit/*`, and dozens of out-of-area `appliance-repair-<city>-<state>`
  probes for cities this business doesn't serve) — ignore, don't build pages for those cities
  (business-scope discipline, rule #11).

## Standing content rule: no specific warranty/guarantee duration claims (2026-12-10)

- **User removed all "12-month guarantee"/"12-month warranty" duration claims site-wide** (homepage,
  6 core service pages, 13 city pages incl. Charlestown, contact/book-online, several blog guides,
  and the native Rank Math `Service`/`FAQPage` schema on a few posts) — generic "guarantee"/"repair
  guarantee" wording was kept, only the specific "12-month" number was removed. **Do not reintroduce
  a specific guarantee duration in new content going forward** — use generic guarantee/warranty
  language without a number unless the user explicitly asks for one.
- **Terms of Service** (`/terms-of-service/`, post 552, plain Gutenberg `post_content` — no
  `_elementor_data`, edit via normal `wp_update_post()`) was initially left alone since its "Our
  Guarantee" clause is the actual legal/contractual term, not marketing copy — flagged to the user
  first. User confirmed on 2026-12-10 to remove the number there too: now reads "backed by our
  guarantee on parts and labour for the specific fault repaired" (no duration stated). Site-wide
  "12-month" sweep is now fully complete, including this page.
- **New page / schema gotcha confirmed while doing this sweep:** a handful of blog posts (post IDs
  578, 817, 832, 854, 855, 856, 857 as of this date) carry their OWN schema via Rank Math's native
  schema meta boxes (`rank_math_schema_Service`, `rank_math_schema_FAQPage` — stored as plain PHP
  arrays via normal `update_post_meta()`, safe to edit directly, NOT subject to the `_elementor_data`
  corruption bug above) rather than the hand-written `<script type="application/ld+json">` HTML
  widget used on the 6 core service pages + 13 city pages. When auditing/fixing schema or marketing
  copy site-wide, check BOTH mechanisms — a text match in `_elementor_data` alone will miss these.
  Also present on many posts: a `_hac_precomp_<date>` postmeta key that is NOT rendered on the live
  page (looks like a backup/precompute snapshot) — a text match there is a false positive; always
  verify with a live cache-busted `wp_remote_get` fetch, not just a DB `LIKE` search, before
  concluding a page still has/lacks something.

## GE Dishwasher page added + blog schema system documented (2026-12-18)

- **Request was "write pages for commercial/relevant keywords from GSC if they fit our service."**
  Checked the real GSC query list (24h export) against the existing brand × appliance-type matrix
  (Bosch, Miele, KitchenAid, Electrolux, Whirlpool, GE, LG, Frigidaire, Samsung, Maytag, Sub-Zero
  across fridge/washer/dryer/oven/dishwasher — one post per existing combo) instead of writing
  pages for every query blindly. Out-of-scope queries ignored per rule #11 and the existing
  business-scope precedent: `crownline repair` (a boat brand, not an appliance), `clogged drain
  hobart` (plumbing), `247 commercial hvac repairs hobart` (HVAC noise, same pattern as earlier
  audits). Almost every in-scope query already had a matching page (vacuum, washer, dryer, fridge,
  commercial laundry — already strengthened the same day). **The one genuine, validated gap:**
  `ge dishwasher repair near me` (position 12 even without a dedicated page) — GE has
  fridge/washer/dryer brand pages but no dishwasher one, unlike Bosch/Miele/KitchenAid/Electrolux
  which are dishwasher-only or dishwasher-inclusive. Built `ge-dishwasher-repair-hobart` (post
  1008) matching the exact sibling template/length (~300 words: quick-answer intro, common-faults
  list linking to the generic troubleshooting guides, a "why brand-specific experience matters"
  paragraph, 2-question FAQ) with real GE-specific facts (C-series/F-series fault codes, the
  floor-protect leak-detection lockout, shared-disposer drain line) pulled from a web search, not
  invented. Did **not** speculatively build the other ~30 theoretical brand×type gaps (e.g. Bosch
  fridge, Frigidaire washer) since none showed actual search demand — per the programmatic-seo
  skill referenced below: "Quality over quantity... Over-generation: creating pages with no search
  demand" is a named anti-pattern, not a target to fill in.
- **Reusable reference repo:** `hafiz-adeel-eng/SEO-Skills-` on GitHub (public, read-only clone at
  `/home/user/hafiz-adeel-eng/seo-skills-`) has a `skills/programmatic-seo/SKILL.md` worth
  re-reading before any future keyword-cluster/page-building request — it's the same "validate
  demand, quality over quantity, avoid over-generation" discipline this site already follows.
- **How the brand-guide blog posts (Bosch/Miele/GE/etc., category "Appliance Repair Tips") actually
  get their schema — read `wp-content/novamira-sandbox/hac-blog.php` before touching any of
  these:** they are plain Gutenberg/classic `post` type (no `_elementor_data`, so none of the
  Elementor corruption/cache gotchas above apply — normal `update_post_meta()`/`wp_update_post()`
  is fine). Article + BreadcrumbList + FAQPage JSON-LD is generated **automatically** by a
  `wp_head` hook in that file for every published `post`; FAQPage specifically comes from the
  `hac_faq` postmeta (a plain array of `['q'=>..., 'a'=>...]` pairs) — set that meta and the
  schema appears with no manual JSON-LD writing needed. Required meta for a new one of these:
  `rank_math_title`, `rank_math_description`, `rank_math_focus_keyword`, `hac_faq`, and
  `post_category => [3]` (the "Appliance Repair Tips" category id). Also link the new post from
  the relevant row/FAQ of the **brand hub page** (`appliance-brand-repairs-hobart`, post 553) so it
  isn't orphaned — that page's table + FAQ list every brand×appliance-type guide that exists.

## Vacuum/washer H1/meta retargeted + sitewide telephone-schema bug closed (2026-12-19)

- **Request was "look at the 7-day GSC export, find the highest-impression in-scope queries not
  at #1, and target them in the relevant existing pages' H1/H2/meta" (not build new pages).**
  Out-of-scope noise ignored again (ac/furnace/hvac/electrical/clogged-drain queries — same
  pattern as every prior audit). Two real, high-value gaps found and fixed:
  - **Vacuum page (post 23) title/meta was "Small Appliance Repair Near Me"** — did not mention
    vacuum, Dyson or Shark at all, despite ~60 combined impressions that week across
    Dyson/Shark/vacuum query variants (the single biggest opportunity in the export). Retitled to
    "Vacuum Repair Near Me | Dyson & Shark | Hobart IN", description/focus keyword rewritten to
    match, H2 `6074eb9` renamed "Dyson & Shark Vacuum Repair Near Me" (was Dyson-only), added a
    matching Shark FAQ entry (visible content + the hand-written JSON-LD schema, which was also
    out of sync with 2 FAQ entries already live in the accordion).
  - **Washer page (post 19) H1/title said "Washer Repair" only** — `hobart washing machine
    repair` (17 impressions, position 26) doesn't exact-match. H1 and title both now read
    "Washing Machine & Washer Repair" / "Washing Machine Repair Hobart, IN" to cover both phrasings
    without dropping the existing "washer" targeting.
  - **Declined to act on two queries, flagged instead of implementing:** `$50 appliance repair
    near me today` / `$99 washing machine repair near me` (a specific price point would be
    fabricated — data honesty, rule #12, unless the user confirms a real flat-rate figure) and
    `bosch authorized repair near me` (no evidence this business holds authorized-dealer status
    for any brand — don't claim it without verification).
  - **While fixing the vacuum page's Service schema, found and fixed the same `telephone` field
    bug documented in the dishwasher-page session** (the JSON-LD `provider.telephone` was set to
    the booking *email* address instead of the phone number) on this one remaining page. Then did
    a sitewide regex sweep (`"telephone"\s*:\s*"bookings@` across every published page/post's
    `_elementor_data`) and confirmed zero other live pages still have it — don't reintroduce this
    when copying/adapting a page's schema block for a new page.

## "Tumble dryer" added as a supporting term only, not a main keyword (2026-12-19)

- User asked to add "Tumble Dryer Repairs" as a service, then clarified mid-task: **not as a main
  keyword, only supporting.** On the dryer page (post 22), title/meta description/focus_keyword
  were reverted to stay "dryer repair"/"clothes dryer repair" only (the main target, unchanged
  from before); "tumble dryer" was kept only as (a) a parenthetical in the hero subtitle body text
  and (b) a dedicated FAQ Q&A ("Do you repair tumble dryers in Hobart?") in both the visible
  accordion and the FAQPage JSON-LD schema. **General rule going forward:** when a term is
  explicitly flagged as "supporting" rather than a primary target, it belongs in FAQ/body copy
  only — never in title, meta description, H1, or H2, which are reserved for the main keyword set.
- Also confirmed `crownline repair` (recurring GSC noise flagged in earlier audits) is a powerboat
  brand (Crownline Boats, West Frankfort, Illinois) — unrelated to appliance repair, correctly
  ignored every time it's appeared in Search Console exports.
- Same supporting-only treatment applied to `oven mechanic near me` on the oven page (post 20,
  FAQ `fe2a1c0` + schema `c431da1`) and `dishwasher mechanic near me` on the dishwasher page
  (post 21, FAQ `1a955cf` + schema `602daf8`) — title/meta/focus_keyword untouched, FAQ-only.
- `fridge mechanic near me` (added 2026-12-10, before this "supporting-only" distinction existed)
  is more prominent than the others — it's an H2 heading as well as an FAQ entry. User confirmed
  2026-12-19 this is fine left as-is (more prominent placement helps lead capture, not a problem
  to fix for consistency's sake) and gave standing discretion: **going forward, decide per keyword
  whether it gets H1/H2-level prominence or FAQ-only "supporting" placement based on what serves
  lead capture best — only hold back to FAQ-only when the user explicitly says a term is
  "supporting"/secondary; otherwise use judgment rather than defaulting to the lighter touch.**
- **Fridge/freezer/refrigerator: one hub page, not three** — user asked whether these three terms
  need dedicated separate pages. Answer given and accepted: no — "fridge" and "refrigerator" are
  the same appliance/intent (already both covered via H1 "Refrigerator Repair..." + FAQ tabs using
  "fridge"), and real demand for standalone/chest freezer specifically has been consistently low in
  GSC exports (e.g. "freezer servicing" = 1 impression). Splitting into separate pages would be
  cannibalizing duplicate content against rule #9. Audited the existing page (post 18) instead:
  "freezer" was present in body copy/intro/signs-list and linked to its own troubleshooting guide,
  but had no dedicated H2 or FAQ of its own (the one freezer-related FAQ tab was about *commercial*
  units). Added a standalone/chest-freezer FAQ entry (visible accordion `22c12dd` + schema
  `e2c465c`) and `freezer repair hobart` to the focus keyword list to round it out — this is the
  template to follow any time a service area has 2+ near-synonymous terms: one hub page, audit
  which term is under-covered, fill the gap at FAQ level rather than forking a new page.

## Washer/dishwasher term audits (2026-12-19, same "one hub page" pattern as fridge/freezer)

- **Washer page (post 19):** audited "washing machine" (35), "washer" (35), "laundry" (4) —
  already strong (H1 says both "Washing Machine & Washer"), and the 4 "laundry" mentions are all
  generic body-copy usage ("your laundry", "laundry floor"), not a distinct missed search intent
  — residential shoppers say "washer"/"washing machine" repair, not "laundry repair"; that term
  only has real demand in the *commercial* context, already served by the separate commercial
  laundry page. **No gap found, nothing changed.**
- **Dishwasher page (post 21):** audited "dishwasher" (86, very strong) vs "dish washer"/"dish
  machine" (0). Low but real demand existed for the latter (`hobart dish machine repair`, 1
  impression in the Dec 19 export) so added one supporting FAQ ("Is a dish machine the same as a
  dishwasher?") to the visible accordion `1a955cf` and schema `602daf8`, same light-touch pattern
  as the freezer and dish-machine-style terminology fixes above — title/meta untouched.
- **General pattern now established for "does X page need a dedicated page for term Y":** check
  real mention counts for every synonym/variant in the page's `_elementor_data`, check whether the
  gap (if any) reflects a real distinct search intent or just generic phrasing, and if real but
  low-volume, close it with a small supporting FAQ rather than a new page or a title/H1 change.

## Samsung Dishwasher page added, same validated-gap pattern as GE (2026-12-22)

- **Request was "new article, use the GitHub SEO-Skills repo" with no topic given.** Re-read the
  repo's `content-strategy` skill (information-gain gate: before writing, state one sentence on
  what it adds that existing top results don't have — if you can't, don't write it) and replicated
  the exact GE-dishwasher gap pattern from 2026-12-18 against the brand × appliance-type matrix:
  confirmed via direct DB query that Samsung has fridge/washer/oven/dryer brand-specific posts but
  **no dishwasher post**, matching a real (if small) earlier GSC signal (`samsung dishwasher
  repairman`, 1 impression). Built `samsung-dishwasher-repair-hobart` (post 1011) as a plain
  Gutenberg `post` (category 3, auto-schema via `hac-blog.php` — no manual JSON-LD needed), same
  ~300-330 word sibling template as GE: quick-answer intro, "Common Samsung Dishwasher Faults" H2
  linking to the existing generic troubleshooting guides (not draining, won't start, not cleaning,
  leaking, info codes on display), a "why brand-specific experience matters" paragraph, 2-question
  FAQ via `hac_faq` postmeta. Facts (5C/5E/OC/OE drain-overflow codes, Waterwall spray-arm reflector
  fault, Child Lock/Delay Start false-"won't start" causes, LC/LE leak code, 4C/4E water-supply code)
  pulled from a WebSearch (samsung.com support pages, ifixit.com), not invented. Cache-cleared and
  live-verified (code 200, schema valid: Article + BreadcrumbList + FAQPage).
- **Linked from the brand hub page** (`appliance-brand-repairs-hobart`, post 553) same as every
  other brand guide: added "Samsung (dedicated Samsung guide)" to the Dishwashers table row, and
  appended a cross-link sentence to the existing "Do you fix Samsung washing machines?" FAQ answer
  ("See our Samsung dishwasher repair guide for dishwasher-specific faults."). Both confirmed live.
- **Post 553 `str_replace` note (corrected 2026-12-22):** the first replace missed, but a retry with
  the same `chr(226).chr(128).chr(148)` em-dash matched, so the em-dash was not the cause (cause
  not established). When a replace misses, read the live substring and check whitespace/newlines.

## Brand colour (2026-12-22)

- Navy is `#021131` (Elementor kit "Primary", `HAC_NAVY` in `hac-blog.php`). Never use another blue.
  Sitewide scan found one stray, `#0B2A4A` in `novamira-sandbox/hac-sticky-call.php`, now fixed.
- User chose to keep blog CTA buttons orange (they sit on a navy box).

## Indiana expansion research (2026-12-22, research only, nothing built)

- Google Ads Keyword Planner, avg monthly searches, "appliance repair <city>": Kokomo 210, Muncie
  210, Valparaiso 210 (page exists), Terre Haute 140, Anderson 140, Hammond 90, Richmond 90, Marion
  70, La Porte 50 + 30, Michigan City 40. Bids in that account are PKR, not USD.
- More volumes (same tool, US): Fort Wayne 720, Evansville 480, Bloomington 390, Lafayette 320, Carmel
  260, Fishers 210, South Bend 170, Greenwood 170, Columbus 140, Noblesville 140, Elkhart 110, Goshen 90,
  New Albany 90, Jeffersonville/Mishawaka/Greenfield/Martinsville/Avon 70, Indianapolis 1,300.
  Strong rivals seen: Bloomington (Mr. Appliance 859 five-star), South Bend (A1, 4.9 from 234 Google).
  Suggested order: Anderson, Lafayette, Evansville, Columbus, Richmond.
- Best match for "weak reviews + new sites": Kokomo. Closest to Hobart: Michigan City / La Porte.
- Google Business Profile ratings and DR/DA were NOT verified (no tool access); third-party
  directory ratings and RDAP domain ages were used. Check Google Maps before building.
- Do not build pages for a city until the user confirms the business really serves it.

## Kokomo page built (2026-12-22)

- `/appliance-repair-kokomo/` (page 1017, cloned from Charlestown 1006), linked from service-areas
  (709). One page only: Keyword Planner shows a single demand pool ("appliance repair kokomo", 210/mo
  US); separate appliance/brand pages for Kokomo have no measurable demand and would cannibalize.
- Never imply a Kokomo office or promise same-day there. Contractors are local (see rule 14).
- User confirmed 2026-12-22: Kokomo is served, visits are by appointment, and the visit fee
  is credited toward the repair. Never print the fee amount: user wants customers to ask on the call (all cities).
- Page also targets kitchen appliance repair and vacuum repair (own H2 + FAQ each), at user's request.
- 2026-12-22: user's Kokomo Keyword Planner CSV (710 terms, 44 out of scope) clustered onto this page:
  refrigerator promoted to H2; added gas/electric stove, compressor, ice maker, cost, home visit vs
  shop, and maintenance sections. All in-scope terms sit in the 10-100 bucket ("50"). "Air cooler
  repair" 500 (+900%) is out of scope. Commercial in Kokomo confirmed by the user 2026-12-22; section added.
- No separate appliance+city pages (user agreed 2026-12-22): city page links to the main service pages.
- Local angle: Kokomo water ~21-23 gpg (Culligan citing Indiana American Water 2025 report).
- Content HTML widget `6c0ebb1` must be wrapped in `<div class='acx'>`; Charlestown was missing it
  and was orphaned, both fixed. Do not add BreadcrumbList by hand: the site already emits one.
- Do not fetch sites this session's network blocks by routing through the client's WordPress server.

## Muncie page built (2026-12-22)

- `/appliance-repair-muncie/` (page 1022, cloned from Kokomo 1017), linked from service-areas (709) and
  Kokomo. Demand: "appliance repair muncie" 210/mo US; "washing machine repair muncie" 10; rest no data.
- Unique angle: Ball State rentals (tenant vs landlord, IC 32-31-8-5, turnover checklist) and 22 gpg
  water (Indiana American Water sheet). Only ~5% 7-word overlap with Kokomo; keep that bar for new cities.
- User confirmed 2026-12-22: Muncie has the company's own LOCAL contractors who do home visits, see
  rule 14. Do not claim a Muncie office or address.
- 2026-12-22: user's Keyword Planner CSV (710 terms, bids match the Muncie geography) targeted on this
  one page. Its "50" is the 10-100/month bucket, not a real volume of 50. Added ice maker, gas stove,
  same-day/emergency, commercial, cost and part-replacement sections. Excluded: AC/HVAC, exhaust fan,
  water heater, rival business names, DIY part shopping. Never print repair prices without user figures.
- Muncie depth pass 2026-12-22 (same method as Kokomo): at-a-glance table, refrigerator H2, washer door
  seal, brand links, older-home section (median ~1963, ~48% renters), commercial fault table, free
  recycling at East Central Recycling (Muncie Sanitary District). Rising YoY terms in its CSV:
  commercial, ice maker, gas stove, washer seal, same-day/24-hour.
- User confirmed 2026-12-22: Muncie contractors also repair commercial appliances.
- Vacuum has strong local rivals (T&H Sweeper, Mann's).

## Terre Haute page built (2026-12-22)

- `/appliance-repair-terre-haute/` (page 1027), linked from service-areas, Kokomo and Muncie. No boxes.
  Text overlap 1-2% with Kokomo/Muncie. Angle: Wabash flood/power-cut advice, ZIP-by-ZIP homes, propane
  conversion, symptom-first washer help, "what a good visit looks like" (answers rivals' bad reviews).
- User's CSV matches the Terre Haute DMA (Keyword Planner location ID `200581`), wider than the city.
  Its "500" is the 100-1,000 bucket; exact figures: washing machine repair 170 (falling: 260 in Jan to
  30 in Nov), appliance repair near me 110, appliance repair terre haute 110 (140 US-wide),
  refrigerator repair 70. To identify an unlabelled CSV, match its bids against planner locations.
- Second CSV (509 "appliance repair" modifier terms, same DMA) added emergency/same-day, affordable,
  maintenance and "reliable" wording. The 7 in-scope "500" rows are one 110/mo pool. Never claim
  "certified", "licensed" or "authorized": the user has not confirmed any.
- User confirmed 2026-12-22: Terre Haute has local contractors, they repair commercial appliances too,
  and the visit fee is credited toward the repair.

## Service page to city page links (2026-12-22)

- All 6 core service pages link to Kokomo, Muncie and Terre Haute with appliance-specific anchors, in a
  plain line under the area pills (last text widget of the areas section: 704eead, b6b5625, 95ee59c,
  0019667, 034be29, a63dfdf). Add every new city page there too.

## Sitemap (2026-12-22)

- Official sitemap: `/sitemap_index.xml` (Rank Math, auto-updating; 113 published URLs + 4 categories,
  none missing). `/sitemap.xml` was 404, now 301 to it via Rank Math Redirections. Never upload a static
  crawler-made sitemap: the user's file had the same URLs plus 8 `/page/N/` archive pages and goes stale.

## History / context notes

- Business: Hobart, **Indiana, USA** appliance repair (confirmed by user — NOT a mistake; original
  Tasmania/Australia identity was replaced intentionally). Phone: (219) 249-0798.
- Core service pages (6): fridge, washer, oven, dishwasher, dryer, vacuum/small-appliance.
- 12 Indiana city pages (Portage, Merrillville, Valparaiso, Crown Point, Griffith, Schererville,
  Dyer, St. John, Munster, Highland, Lake Station, Cedar Lake) — rewritten with real local
  research in a prior session; keep that bar for any future local page.
- Blog index (`/blog/`) + service pages have "Related Guides" cross-link sections — keep wiring
  new content into these.
- Known recurring mistake to avoid: building short, templated, boilerplate-paragraph pages
  (happened with the 6 small-appliance pages on 2026-11-28 — being redone with real depth).
