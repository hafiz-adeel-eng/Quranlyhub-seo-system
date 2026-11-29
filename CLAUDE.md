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
- robots.txt should stay a single wildcard `User-agent: *` allow rule (current state is correct)
  so AI search-discovery bots (`OAI-SearchBot`, `PerplexityBot`, `Claude-SearchBot`) aren't
  silently blocked.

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
