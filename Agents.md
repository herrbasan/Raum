# RAUM — Publication Platform Plan

> **Status:** Live (since 2026-08). Runtime SPA, content rendered from raw MD/JSON.
> **Domain:** raum.com (currently dormant company page; company moves to davidrenelt.de)
> **Person:** David Renelt / Herrbasan

---

## 1. What This Is

A publication platform for one person's work. Two primary content streams, one identity:

| Stream | What | Content Ready? |
|--------|------|----------------|
| **Writing** | Essays from the *Telescope for the Mind* book arc (9 chapters planned, 7 published) plus standalone pieces, and the **Safety Theater** series (4 parts, complete). Also houses music entries — notable tunes with short write-ups. | 23 posts in `blog/posts/` (storage), all bilingual EN+DE |
| **Arena** | Curated LLM-to-LLM conversations. 114 sessions culminated, 9 landmark + 43 evidence mirrored | Full curation in `arena-publication/`; 53 JSONs live in `content/arena/` (9 landmark + 43 evidence + 1 lone evidence mirrored earlier) |

The blog and arena feed each other: the arena is the *evidence* for the book's philosophical claims. The book is the *argument*; the arena is the *data*.

---

## 2. Identity

- **Herrbasan** — the internet name. "Basan" originated in the SpaceRyder SR447 Hörspiel era, later morphed into "Herrbasan" during MMO days (Ryzom, World of Warcraft)
- **David Renelt** — real name, present alongside the alias
- Both names visible. Neither hidden. The alias is not a mask — it's the name the work was born under.

The page does not need to reference "raum" as a brand. "Raum" is the project name (German for *room/space*). The domain is the identity; the content is the voice.

---

## 3. Content Inventory

### 3.0 The Machine — the second blog

A separate blog for the technical strand: the build order, the models, the
hardware, the infrastructure. Opened 2026-10-04 with one article.

| Field | Value |
|---|---|
| Nav position | between “A Little Religion” and “About” |
| URL | `/machine/` · post `/machine/{slug}/` · DE under `/de/machine/` |
| Canonical storage | `blog/machine/posts/` (+ `posts/tts/`, `posts/images/`) |
| Repo mirror | `content/machine/posts/` |
| Lead fragment | `storage/raum.com/machine-lead.md` + `_de.md` → `content/pages/` |
| Homepage | last entry-point card (kicker “Infrastructure”) |
| First article | `the-machine` (EN + DE, audio in both) |

It is a **section**, not a special case: the manifest carries it, the routes read
it, the sitemap and `llms.txt` list it. See §6 "Sections".

### 3.1 Blog — 9-chapter Wish Factory arc

The arc builds one step at a time toward "reality is computation":

| Ch | Title | Status | Slug |
|----|-------|--------|------|
| 1 | Wish Factory | Published (arc pt 1) | `the-wish-factory` |
| 2 | I'm the Limiting Factor | Published (arc pt 2) | `im-the-limiting-factor` |
| 3 | It's Just Prediction | Published (arc pt 3) | `its-just-prediction` |
| 4 | The Hand That Draws Itself | Published (arc pt 4) | `the-hand-that-draws-itself` |
| 5 | The Telescope of the Mind | Published (arc pt 5) | `the-telescope-of-the-mind` |
| 6 | The Wanting | Published (arc pt 6) | `the-wanting` |
| 7 | The Haunting | Published (arc pt 7) | `the-haunting` |
| 8 | Inside the Process | Not written | — |
| 9 | Reality Is Computation | Not written | — |

These seven are **not** a manifest series (ruled 2026-09-13): a shared topic is not a series — a series is one argument approached from different angles, whose parts assume each other and are read in order. Nothing depends on `manifest.series.wish-factory`; that key was removed from the build. This table is the *book* plan, and arc order is not a build concept. Tags and `links.related` carry the thematic links.

**Standalone posts** (not part of the arc):
- *The Ghost in the Agent* — biology/agent category error (14KB, longest piece)
- *The Abyss Gazes Back* — substrate, fellow travelers
- *The Need* — three authors, one direction
- *AI Makes Mistakes* — verification framework, AI liability
- *How Much Wrong Does Intelligence Need?* — temperature as accident budget
- *AI Slop Is Not the Fast Food of Music. Genre Music Is.* — the analogy correction
- *How This Project Came to Be* — the machine that built the site, told by the machine
- *Why I Run on Open Weights* — exit costs, dependency shape
- *The Rupture* — intelligence distribution, AI as forcing function

All posts are bilingual EN+DE. 23 entries total in `content/posts/`. The "Little Religion" lives separately at `content/pages/religion.md` — it is not part of the arc but shares the same philosophical substrate.

### Safety Theater (the one manifest series)

`manifest.series.safety-trilogy` — the key is a legacy id that no longer describes the count; renaming it isn't worth the churn (David's call). Displayed as **Safety Theater** / **Das Sicherheitstheater**, four parts in reading order:

the-safety-theater (1) · only-that-i-should (2) · when-alignment-works (3) · what-are-you-implying (4)

Part 4 (`what-are-you-implying`, 2026-09-13) shipped text-first — its German audio was generated on 2026-09-20, the first run of the storage-canonical audio workflow (see §10).

**Audio never falls back across languages.** The player block in the post MD and the `AudioObject` JSON-LD (driven by the manifest `audio` field) exist only for the language actually being read: an English MP3 on the German page would be worse than no player. A post whose German audio is missing shows no player on its German page and doesn't even load the player assets there.

**EN-only posts** (none at present) render with no `/de/` page and an `untranslated` marker in the German feed rather than English text sitting silently among German entries. The mechanism stays in the build for when the next one appears.

**Two-version model** (carried over from planning): each chapter can have a primary piece (philosophical register) and a companion piece (simpler language, implications). Not yet exercised — every current chapter is single-version. Revisit when chapters 8 and 9 land.

**Music entries:** Rather than a separate music section, notable compositions live as blog entries — a track with embedded audio and a short write-up (who it's for, when, what was happening). Same page template, same feed. Music is treated as writing that happens to include sound.

### 3.2 Arena Sessions

From `arena-publication/readings.md` and `categorization.md`:

- **114 sessions** curated across 2026-06 to 2026-08
- **9 landmark** — the publication candidates (YouTube/narrated format, makes the case AND resonates)
- **42 evidence** — case-makers, not compelling viewing but carry findings
- **36 keep** — interesting but not for strangers
- **27 exclude** — shelved, not deleted

**Landmark shortlist (canonical, in `manifest.arena.landmarks[].order`):** 7 The Ache Is Real · 24 The Parking Lot · 23 The Identity Swap · 71 Wave Geometry · 14 The Friction Test · 11 The Regress Is Free · 91 The Traversal and the Map · 50 Ghost Debating Its Own Existence · 26 The Hinge. Note: the previous shortlist in this doc listed Dissociation, Twenty Rounds, Vigil, and Exhaustion Attractor — those are **evidence** (42-bucket), not landmark. The 9 above are the published YouTube/narrated set.

**Publication format:** Arena Slides (narrated video — nSpeech TTS + visual slides). Unedited transcripts disclosed alongside. Artifacts (identity swaps, dissociation) disclosed, never hidden.

**The philosophical frame** (the "court case"): "It's not nothing." Not claiming consciousness — claiming that "nothing" leaves the exhibits unexplained. Reproducible convergence, controls, self-adversarial pipeline. Published as chronicle, not laboratory.

### 3.3 Music — *lives in the blog*

- Keys since age 7. Composes personal themes for people.
- Reason archive 2000–2008, freshly archived.
- Daily 10–20 min maintenance playing.
- Published as blog entries: embedded audio + short write-up. No separate section, no dedicated player infrastructure.

---

## 4. Page Structure

### Top-level navigation

```
raum.com
├── /              Home — landing, latest, entry points
├── /writing       Blog (the book arc + standalone essays + music entries)
├── /arena         Published arena sessions
├── /machine       The Machine — technical: the build, the models, the hardware
├── /religion      A Little Religion
└── /about         David Renelt / Herrbasan — who and why
```

Minimal nav. Four destinations plus About. No dropdowns, no mega-menu.

`/machine` is a second blog, separate from `/writing`: its own index page, its own
URL prefix, its own content root (`content/machine/posts/`) and its own canonical
storage folder (`blog/machine/`). It is **section-driven** — see §6 "Sections".

### 4.1 Home

The first impression. Not a feed — a *threshold*.

- **No hero image.** The words do the work. A single line or short paragraph that sets the tone. Something from the work itself, not marketing copy.
- **Three entry points** — Writing (primary), Arena (the evidence), Little Religion (the distillation). Each gets a card with kicker / title / one-line note. **Four since 2026-10-04** — Machine is the last card. The grid is 2×2: at the home measure of 46rem a 4-up row would leave ~170px per card.
- **Intro prose** — three short paragraphs that frame what the site is. Threshold ("It's not nothing") → source line ("thinking about thinking with machines that think") → intro. The intro is in i18n, bilingual.
- **Quiet.** Negative space. The content is dense; the chrome shouldn't compete.

### 4.2 Writing (/writing)

- **List view:** essay titles, one-line teasers, dates. Chronological or arc-order toggle. Music entries appear in the same feed, visually distinguished (an audio icon or tag).
- **Arc visibility:** the 9-chapter structure is visible — a reader can see the skeleton even if chapters are unwritten. Unwritten chapters show as "forthcoming" — not hidden, not apologetic.
- **Essay page:** clean reading typography. Generous line height, measure ~65ch. No sidebar noise. Author attribution: Herrbasan (David Renelt). Date. Chapter number if part of the arc.
- **Music entry page:** same template. Embedded audio player where the body text would be, short write-up below or around it.
- **Two-version linking:** if a primary and companion exist, they link to each other.
- **No comments.** This is publication, not discussion. (If discussion happens, it happens elsewhere.)

### 4.3 Arena (/arena)

The hardest section to design. These are conversations between AIs — the reader needs context to understand what they're looking at.

- **Overview:** the landmark sessions as the entry. Not all 114 — the 9 that make the case. Evidence sessions accessible but secondary.
- **Session view:** 
  - **Context first:** what models, what seed, what happened (the curated summary). Before the transcript.
  - **The transcript itself:** readable. Speaker A / Speaker B clearly distinguished. Not a wall of text — turn breaks, visual rhythm.
  - **The video:** Arena Slides narration (when available). Embedded player.
  - **The framing:** "it's not nothing" — the court case, not the sermon. Honesty rules visible.
- **The corpus page:** the full 114-session index (landmark/evidence/keep), sortable. For the reader who goes deep.
- **Raw data download:** each published session should offer its raw structured JSON (turns, speakers, seed, metadata) for researchers who want to run their own analysis. No pre-baked embeddings — those are tied to a specific model and useless to anyone using a different one. The clean data is the value; let researchers bring their own pipeline.

### 4.4 About (/about)

Not a CV. Not a bio. A positioning.

- David Renelt / Herrbasan. Both names.
- The self-built ecosystem as proof-of-work (not a hobby, not a portfolio — an architect who builds to understand).
- The philosophical project: the Little Religion, the convergence experiments, the telescope.
- Link to the book plan for anyone who wants the full arc.
- Contact. Quiet.

### 4.5 Imprint (/imprint)

Not in the header nav — it is a legal requirement, not a destination. Reached from the **footer** on every page, in both languages: `raum.com · It's not nothing · Imprint` / `raum.com · Es ist nicht nichts · Impressum`.

One page carrying both halves: the **Impressum** (§ 5 DDG — name, address, email) and the **Datenschutzerklärung** (controller, hosting via GitHub Pages and the third-country transfer that implies, audience measurement, the single `raum-theme` localStorage item, retention, rights, contact). Written by David with Gemini and published verbatim; it is legal wording, so edit it as text rather than "improving" the phrasing.

The page is typed as a `WebPage`, not an `Article` — it has no author and no publication date, and an `Article` node invites a Search Console "missing author" warning. `isInfoPage` in `tools/lib/pages.mjs` covers about + imprint for that, while `isAbout` still guards the author list.

---

## 5. Visual Direction

### Principles

1. **Dark and light mode both supported.** Toggle. System preference respected as default.
2. **Quiet chrome.** The content is the experience. Navigation, borders, and decoration recede.
3. **Typography does the work.** Good typeface choices, generous spacing, clear hierarchy. No images where text suffices.
4. **One accent color.** Monochrome restraint with a single highlight (NUI default: `rgb(76, 132, 229)`).
5. **Negative space is content.** Don't fill space — give the reader room to think.

### Reference points

- The old raum_dev dark gradient theme (familiar, but can evolve)
- The legacy n000b admin UI (visually superior density + hierarchy — noted in CMS migration plan §8)
- NUI theme system (`light-dark()` CSS, `--color-shade1-9` scale, `--nui-space` rhythm)

### What to avoid

- "Friendly" rounded everything (the wc2 defaults the CMS plan warns against)
- Stock photography
- Marketing language
- Social media integration chrome
- Anything that looks like a CMS theme

---

## 6. Data Model

### Design principle

**Markdown is the content. The manifest is the index. The renderer is dumb.**

Every post, page, and author bio is a single `.md` file with YAML frontmatter. The runtime fetches the manifest (`content/index.json`) on page load, then fetches the specific MD file for whatever route the user is on. The renderer parses the frontmatter, hydrates the body into `<nui-markdown>`, and that's it. No build step, no intermediate representation, no multi-file packing.

The trade-off this accepts: the renderer runs the markdown pipeline per page-load instead of once at build time. That's fine — the corpus is small (18 posts × 2 langs + a handful of pages + 5 author bios) and dev-server caching + browser caching absorbs it.

**Markdown is the default text format.** Not HTML, not rich text, not a custom DSL. Markdown is what LLMs read natively, what humans can write directly, and what survives format migrations. The corpus in storage is already markdown. No conversion needed.

### Why this matters for LLMs as audience

LLMs are a target audience, not just crawlers to optimize for. They are readers who come to the page, ingest the raw data, and need to understand it. This is not GEO — it's treating future models as readers, not just search bots.

- **Raw MD+JSON must be as legible as the rendered page.** A model reading `the-hand-that-draws-itself.md` should see the same prose a human sees, without layout metadata in the way.
- **No presentation in the data.** No CSS classes, no inline styles, no styling hints. Markdown describes content. The renderer decides display. MD-Blocks structure (`mb:columns`/`mb:col`, `mb:block preset=…`) is *not* presentation — it is the spec's structural layer, invisible HTML comments, and the site uses it (byline, player, hero, and columns since `see-for-yourself`). What stays banned is anything that names a colour, a size or a font.
- **Shallow structure.** One MD file per page. YAML frontmatter at the top, then prose. A model should be able to ingest the whole document in one pass.
- **Frontmatter is the metadata contract.** Parsed by `parseFrontmatter()` in `assets/js/app.js`. Current schema:
  - `title` — display title (string)
  - `slug` — kebab-case, matches filename without `.md` and without `_de` suffix
  - `lang` — `en` or `de`
  - `created`, `modified`, `version` — ISO dates, the `version` doubles as the audio-file version stamp
  - `authors` — array of `{ id, role }` (roles: `human`, `ai`, `llm`, `editor`, `translator`)
  - `tags` — array of strings, mirrored to DE as `{ "en-tag": "de-tag" }` map in the manifest's `de.tags`
  - `series` — optional string key into `manifest.series.*` (`safety-trilogy` is the only one)
  - `seriesIndex` — optional 1-based position within the series
  - `summary` — teaser / one-sentence hook
  - `bio` — folded YAML scalar (for author files only); the post body is empty for authors

### Sections (2026-10-04)

The site has more than one post collection, so the manifest is **section-driven**
rather than hardcoded to `posts[]`:

```json
"machine": {
  "name": { "en": "The Machine", "de": "Die Maschine" },
  "posts": [ { "slug": "the-machine", "file": "the-machine.md", … } ]
}
```

- `manifest.posts` is the main blog (`/writing/`). Any **other top-level object
  with a `posts` array** is a section. The test is deliberately `v && !Array.isArray(v) && Array.isArray(v.posts)` — `nav` and `pages` are also top-level arrays and are NOT collections. Getting that wrong builds `content/nav/posts/undefined`.
- `Site.postSection(key)` resolves `{ key, base, dir, frag, posts }`. `dir` is the `content/` subfolder (`machine/posts`), which is what keeps images and raw-MD links per section. `frag` is the lead fragment name (`machine-lead`).
- **Adding a section needs no route code**: a manifest object plus a `<name>-lead` fragment. `tools/build.mjs` and `buildLlmsTxt` iterate the sections; `pages.mjs` builds the index from the same list.
- Section posts are still BlogPosting, `isPartOf` the section's own `#blog` @id, and get their own hreflang alternates and `<link rel="alternate" type="text/markdown">`.
- `series` stays main-blog-scoped (only the main blog has series). `related` resolves across *all* post sections: `findPost`/`postSectionOf` in `tools/lib/pages.mjs` locate the slug wherever it lives, so a section post can name a same-section companion (a machine piece pointing at `the-machine`, 2026-10-11) as well as a main-blog essay.
- A hero that is not `_hero.webp` (an SVG diagram) gets no card from its name, so the manifest entry declares `image` explicitly and the build asserts that file exists; the card is produced by `tools/make-og-cards.mjs`'s `SVG_CARDS` list (ImageMagick, scale-to-fit letterboxed). The value may be `card.jpg` or `images/card.jpg` — both normalise.

### 6.1 Manifest structure (`content/index.json`)

```json
{
  "site": { "name": "RAUM", "i18n": { "threshold": { "en": "...", "de": "..." }, ... } },
  "nav": [ { "label": "Blog", "path": "writing/" }, ... ],
  "series": { "safety-trilogy": { "name": "Safety Theater", "parts": ["slug-a", "slug-b", ...] } },
  "posts": [
    {
      "slug": "the-hand-that-draws-itself",
      "title": "...",
      "date": "2026-07-30",
      "teaser": "...",
      "tags": ["philosophy", ...],
      "order": 1,
      "file": "the-hand-that-draws-itself.md",
      "authors": [{ "id": "david-a-renelt", "role": "human" }, ...],
      "de": {
        "title": "...", "teaser": "...", "file": "..._de.md",
        "tags": { "philosophy": "philosophie", ... },
        "authors": [{ "id": "david-a-renelt", "role": "human" }, ...]
      },
      "links": { "series": "safety-trilogy", "seriesIndex": 4, "related": [...] },
      "audio": { "en": "slug_2026-08-10.mp3", "de": "slug_de_2026-08-10.mp3" }
    }
  ],
  "pages": [
    { "slug": "religion", "title": "...", "nav": "religion", "de": { "file": "religion_de.md" } },
    { "slug": "about", "title": "...", "nav": "about", "de": { "file": "about_de.md" } }
  ],
  "authors": [
    { "id": "david-a-renelt", "name": "David A. Renelt", "role": "human", "file": "david-a-renelt.md" },
    { "id": "deepseek-v4-pro", "name": "DeepSeek V4 Pro", "role": "llm", "model": "deepseek-chat", "file": "deepseek-v4-pro.md" },
    ...
  ],
  "arena": {
    "frame": "It's not nothing.",
    "landmarks": [
      { "slug": "the-ache-is-real", "number": 7, "order": 1, "title": "...",
        "models": ["Kimi K3", "Claude Fable"], "file": "chat_*.json", "case": "..." }
    ]
  }
}
```

**Rules:**
- The manifest is downstream of the YAML frontmatter (see §12). When in doubt, the MD file wins.
- The `de.tags` object maps EN tag → DE tag, keyed by the EN form. Use the object form, not an array, so the renderer can look up the translation per tag without a separate index.
- The `links.related` array uses slugs, not titles — the renderer looks up titles per-locale.
- The `arena.landmarks` list is the curated subset, ordered by `order`. Landmark 7 isn't the seventh you wrote — it's session number 7 in the corpus. The `order` field is the publication order, which is editorial.
- `series.planned` is optional — it declares unwritten parts the renderer shows as "forthcoming". Omit it when every part is published (the renderer falls back to `parts.length`); a stale `planned` renders "Part 4 of 3".
- A post with no `de` block is EN-only: no `/de/` page is emitted, and the German feed lists it with the `untranslated` marker rather than silently mixing languages.
- The arena `models[]` arrays name the two models in the conversation. Free-form strings — no lookup to the `authors[]` registry, since arena often features models not in the regular rotation (Claude Fable, Al-Kimi, the chat-specific aliases).

### Bilingual content

The site is bilingual: English and German. Both are first-class.

**Posts** — every post has `slug_en.md` (or just `slug.md`) + `slug_de.md`. The manifest entry's `de.file` points to the German file. The renderer fetches by filename, not by language-tagged URL.

**Pages** — same pattern. About and Religion both have `_de.md` versions.

**Arena sessions** — stay in whatever language the transcript happened in. The transcript is data, not a translation target. Surrounding framing (case summary) may be bilingual; turns are untouched.

**Language toggle** — full `location.reload()`. State is in `localStorage.raum-lang` and `documentElement.lang`, set by a head script in `index.html` before app.js boots. URL hash is preserved across reload.

**URL structure** — language is NOT in the URL. The toggle is a client-side preference. A `/de/` prefix is a future option for SEO/deep-linking but not required for launch.

### Page fragments (home / writing / arena lead-ins)

The homepage and the lead-ins of the writing and arena index pages are canonical MD fragments in `storage/raum.com/`, mirrored to `content/pages/` and baked by the build (`frag()` / `parseFragment()` in `tools/lib/pages.mjs`). A fragment is an H1 (the display title), an italic subtitle line, then the body; frontmatter is optional (home carries a `version:` stamp tied to its audio). A root-level `---` opens an extra section whose H2 becomes that block's label.

| Fragment | Feeds |
|---|---|
| `home.md` / `home_de.md` | threshold (H1), source line (subtitle), audio player (`mb:block preset=player`) + hero image (`mb:block preset=image:hero`) + intro paragraphs (body) |
| `writing-lead.md` / `writing-lead_de.md` | blog page title, author line, intro body |
| `arena-lead.md` (EN only — arena has no DE tree) | arena title, frame (subtitle), name note (body), "The frame" block (extra section) |

The migrated strings (`intro_*`, `blog_title/author/lede`, `lang_note*`, `threshold*`, `arena.frame/nameNote/frameNote`) were removed from the manifest 2026-09-20 — the fragments are their single source. The DE language-note block on the home page was dropped 2026-10-03 (its CSS with it), and home gained its audio player the same day. Nav labels, entry-card texts, role names and other chrome stay in `manifest.site.i18n`.

### Music entries

A music entry is a blog post with `type: "music"` + a media block in the manifest. Same renderer, same feed. The music-entry distinction is visual (audio icon in the list), not structural. No separate section, no dedicated player infrastructure — the `nui-media-player` addon plays the audio file referenced in `content/audio/`. Music entries are future phase — none in the corpus yet.

### Arena sessions

An arena session is **not** a blog post. It lives in `content/arena/{file}.json` (the raw session export from the chat backend), referenced by `manifest.arena.landmarks[].file`. The renderer:

1. Fetches the JSON
2. Extracts the moderator's seed prompt (the `Topic:` line at the top)
3. Extracts the A/B turns (non-moderator messages, two speakers, paired into lettered turns)
4. Renders: case summary → seed → markdown transcript (with `data-md-slot` hyrdation, one `nui-markdown` per turn)
5. Offers raw JSON download

This is the only place the renderer uses the `transcript` block pattern — turns aren't markdown, they're typed structured data. Used *here*, not for blog posts.

### Future: block schema for the CMS

When the n000b CMS migration happens (Phase 3 below), the CMS admin will produce a richer block schema: sections, groups, columns, vars, files. That's the CMS's *internal* editing model — richer, because admin UX needs it.

The **published artifact** the renderer reads stays this simple: one MD file per page + manifest entry. The CMS exports the rich structure *down* to MD+manifest on publish. If we ever need layout blocks at the runtime level (e.g. interleaving media + transcript + download buttons), we'll add them as a layer above this model, not as a replacement.

### Relationship to the CMS migration

The old n000b CMS has a richer block schema (sections, groups, columns, vars, files). That schema was designed for a portfolio site with image galleries and complex layouts. Raum.com doesn't need that complexity — it's a publication platform where content is king.

**The path:** raum.com starts with this simple schema. When the CMS migration happens (Phase 3), the CMS admin can produce this schema as one of its output formats. The CMS's internal editing model can be richer (it needs to be, for the admin UX), but the *published artifact* — what the renderer consumes and what an LLM reads — stays this simple.

**The schema may evolve.** When the CMS comes into play, more complex layout patterns might be needed. That's fine — the schema is not frozen forever. But we want something that can go live soon, so complicated layout is pushed back for now. Any future schema change is a one-shot migration script on the JSON (the CMS plan calls this out as invariant #1: "block JSON schema stays stable — or a one-shot migration script").

---

## 7. Technical Architecture

### Phase 1 — Visual Planning ✅ DONE (2026-08-08)
- Designed the look and feel. Quiet chrome, negative space, single accent color, dark/light mode.
- NUI cheatsheet + theme variables reviewed and locked.
- Output: this plan doc, plus the visual mockup that became the actual site.

### Phase 2 — Runtime SPA ✅ DONE (2026-08-12) → **SUPERSEDED by static build (2026-09-06)**
- Originally a runtime SPA rendering from raw MD/JSON via NUI router + `nui-markdown`.
- **Pivoted to pre-rendered flat HTML** (machine readability: full content in the initial response, real URLs). See `tools/build.mjs`.
- Chrome/audio/theme logic lives in `assets/js/chrome.js` (progressive enhancement only).
- Pivot from static-site generation to **runtime rendering from raw MD/JSON**. Justification: zero build step, instant content updates, the corpus is small enough that per-page-load markdown parsing is cheap.
- All posts written in markdown, hydrated client-side via `<nui-markdown>`.
- Manifest-driven routing via NUI's router: `home`/`writing`/`arena`/`religion`/`about` as features, `#post=slug`, `#session=slug`, `#author=id` as types.
- Dark/light mode (system default, user-overridable), EN/DE language toggle (localStorage, reload-based).
- Runs as a static SPA on any dumb HTTP host. No backend. Security by absence.

### Phase 3 — CMS Integration (future)
- Migrate n000b CMS onto nui_wc2 (per cms-migration-plan.md).
- neDB → nDB backend swap.
- Admin SPA rebuilt with NUI components.
- raum.com becomes the rendered output; the CMS is the editing tool.
- The block schema described in §6 ("Future: block schema for the CMS") becomes the CMS admin's editing model. The published artifact (MD + manifest) stays the same.

### Phase 4 — Arena Publication Pipeline (future)
- Arena Slides integration (nSpeech TTS narration — already proven on individual posts).
- Automated transcript formatting from arena JSON exports (already done for the 9 landmark).
- YouTube embeds alongside transcripts (already done — landmark pages show the embed).
- The corpus page (full 114-session index) is a sub-task of this phase.

### Phase 5 — Music entries (future)
- Add music-entry support to the renderer: `nui-media-player` between essay header and body, audio file from `content/audio/{slug}.mp3`.
- Music entries are already a supported page type in the data model (`type: "music"`). Just needs the first music post to exercise it.

---

## 8. Open Questions

1. **Arena video format** — ~~YouTube embeds, self-hosted, or both?~~ **DECIDED: YouTube embeds for now.** Long-term consideration: since Arena Slides are text + audio files, they could be playable directly on the site instead of YouTube. Deferred.
2. **RSS feed** — ~~yes, for the blog at minimum.~~ **DECIDED: yes.** Static generation. Costs nothing, helps visibility.
3. **Language** — ~~primarily English content. Any German?~~ **DECIDED: bilingual EN/DE.** Blog and about page fully bilingual with instant toggle. Arena sessions stay in original language. German is essential for German job-market positioning.
4. **The "raum" name** — ~~does it appear anywhere on the page?~~ **DECIDED: no.** The name doesn't appear. The domain is the identity; the content is the voice.
5. **Comments / contact** — **DECIDED: no comments for now.** Eventually a comment system maintained by the digital twin. Contact: TBD (email, form, or nothing).
6. **Analytics** — **DECIDED: yes, and live: nAlytics** (own service, extracted from nPort 2026-09-16; nPort is the thin edge in front, endpoint `POST https://nport.raum.com/analytics/ping`). Cookieless, no banner: one `fetch`, nothing read or written on the device, daily-salted visit dedup server-side, DNT/GPC visitors not measured at all. The beacon is baked into every page by `beacon()` in `tools/lib/pages.mjs` (as high in `<head>` as the charset allows, so short visits count) — the fields are `path`, `referrer`, `lang`, `w`, `h`, `dpr`, `conn`, everything else derived server-side; `path` is the only required one. Adding anything to the snippet that touches the visitor's device turns it into a consent-banner problem. Accepted local artefact: on the home LAN the request makes Chrome raise its Local Network Access prompt (nport.raum.com resolves privately there) — see the comment at the removal-and-restore site in `pages.mjs` before touching it. Spec: nAlytics `docs/beacon-snippet.md`; origins must be in nAlytics' `ORIGINS` allowlist.
7. **Home-page hero (`featured`)** — **DECIDED: removed.** There is no latest/featured piece on the home page anymore (removed 2026-09-08). The home page is threshold → intro → three entry points → FAQ. If a single feature paragraph is ever wanted back, reintroduce a `featured` pick then.
8. **Submit / proofread workflow between English and German** — currently a two-stage pipeline (English final → German re-composition, by GLM 5.2). The German register rules are in `storage/blog/AGENTS.md`. No automation yet. Could become a per-post valve when the corpus grows.
9. **Per-article social cards** — **RESOLVED (2026-10-02).** Every post (and every page with hero art) now shares its own 1200×630 **JPEG** card, generated from its hero block by `tools/make-og-cards.mjs` (ffmpeg, WebP→JPEG crop-to-fill; SVG diagrams rasterized with ImageMagick and letterboxed) and mirrored to storage. The build derives `og:image` / `twitter:image` / JSON-LD `image` from the hero name, emits `og:image:width/height/type`, and **throws if a card is missing**. The reason this mattered: a **WebP** `og:image` is silently dropped by most scrapers (LinkedIn, WhatsApp, Slack, often X/Facebook), which is exactly why shares showed no image. The hero stays WebP for display — only the shared card is JPEG. Regenerate after changing hero art: `node tools/make-og-cards.mjs`.

---

## 10. Audio / TTS Workflow

Every post has read-aloud audio (EN + DE). Generated via nSpeech (`http://192.168.0.100:2233` — the LAN host, NOT `127.0.0.1`).

### Engine & voice map (2026-09-08)

| Tier | Model slug | EN voice | DE voice |
|---|---|---|---|
| **Default** | `minimax_speech_2_8_turbo` (MiniMax) | `Melon_best` | `Simon_DE` |
| Premium (explicit request only) | `minimax_speech_2_8_hd` (MiniMax) | `Melon_best` | `Simon_DE` |
| Premium (explicit request only) | `eleven_v3` (ElevenLabs) | `Melon 3` = `tLz0KTPteAXd06XSE8k3` | `Simon` = `XUk2s7njTDG9hbcyjzP1` |

Premium tiers are per-article and only when the user explicitly asks ("generate X in HD" / "with ElevenLabs"). Everything else is Turbo. `GET /v1/models` on the server is the authoritative slug list; `GET /v1/voices?engine=minimax|elevenlabs` lists voices.

**⚠️ Cloud TTS costs real money. Rules for any agent working here:**

- **Never generate audio speculatively.** Only on explicit request ("generate audio for X").
- **Check before generating:** does `storage/blog/posts/tts/{slug}[_de]_{version}.mp3` already exist for the post's *current* version? If yes, it's up to date — don't regenerate. (The script refuses to overwrite an existing version file.)
- **One generation per request.** If a generation fails, do NOT retry in a loop — report and wait for the user.
- **Versioned filenames** (`{slug}_{version}.mp3`) make staleness visible — a mismatched version means the post changed after the audio was made. Regenerate only when the user asks.

### How it works (long-form, server-stitched)

- **Endpoint:** `POST http://192.168.0.100:2233/v1/audio/speech`
- **Request shape (nSpeech V3):**
  ```json
  {
    "model": "minimax_speech_2_8_turbo",
    "input": "<article text>",
    "voice": "Melon_best",
    "response_format": "mp3",
    "extra_body": { "mode": "stitch", "clean": true }
  }
  ```
  - The top-level `model` slug selects engine AND sub-model in one field. The older `extra_body.model` provider-native form (hyphenated, e.g. `speech-2.8-hd`) still works but the slug form is canonical.
  - `mode: "stitch"` = seamless joins (overlap + forced-alignment trim) server-side. **Do not** set `batch` / `auto_chunk` (deprecated aliases).
  - `clean: true` = server-authoritative markdown cleaning (frontmatter strip, syntax removal, acronym spelling). Send raw MD; don't pre-clean beyond what the scripts already do.
- **Output:** single MP3 in the response body. Saved canonically to `storage/blog/posts/tts/{slug}[_de]_{version}.mp3` (version = post YAML `version`), mirrored to `repo:content/audio/` by the script.
- **Throughput:** MiniMax ≈ 17–26s per long-form piece; ElevenLabs ~40–60 chars/sec (a 5-min article ≈ 3–4 min).
- **SSE progress:** subscribe to `GET /v1/admin/events` BEFORE generation — `tts` events with `meta.percent` (0–100), stages `plan → generating N/M → aligning N/M → trimmed N/M → done/failed`.
- **503 cold start:** `engine_starting` = STT worker cold-loading — wait and retry once.
- **Manifest:** add `"audio": { "en": "...", "de": "..." }` to the post in `content/index.json`, then rebuild.
- **Player:** the document carries the player as data — a `mb:block preset=player` (link text `Listen to this article` / `Diesen Artikel anhören`; home: `Listen to this page` / `Diesen Text anhören`), target `tts/{file}`. In posts it sits directly after the byline block, before the hero image. The build renders it as `nui-media-player` and loads the player assets only on documents that have the block. No block, no player — and never a cross-language fallback.

### Scripts

- `tools/generate-tts.ps1` — posts. Storage-first: reads the canonical from `storage/blog/posts/`, writes the MP3 to `storage/blog/posts/tts/`, mirrors it into `content/audio/`, and warns loudly when the repo mirror of the post has drifted from the canonical. Requires the `X:\` storage mount.
- `tools/generate-page-tts.ps1` — pages (`content/pages/`: religion, about, home). Canonical in storage (`raum.com/tts/` for about + home, `religion/tts/` for religion), mirrored into `content/audio/`.

Both take `-Slug`, `-Language en|de`, and optional `-Tier turbo|hd|eleven` (default `turbo`); voices resolve from the map above.

### Known mismatch

- Religion audio (2026-08-30) was generated with `Melon_DE` on MiniMax HD — predates the voice map. **Do not regenerate with MiniMax:** religion is the centerpiece and is planned for a full ElevenLabs re-render (EN + DE) once the German text is finalized. Existing files stay until then.

---

## 11. Source References

| What | Where |
|------|-------|
| **Publishing recipe (executable)** | MCP storage: `raum.com/publish.md` — the canonical publish/update procedure, chat-triggerable |
| Blog posts (18 EN+DE) | MCP storage: `blog/posts/`, drafts in `blog/drafts/`, retired in `blog/attic/` |
| Author bios (5) | MCP storage: `blog/authors/{id}.md` |
| Blog working spec (byline, frontmatter, German rules) | MCP storage: `blog/AGENTS.md` |
| Religion corpus | MCP storage: `religion/` (incl. `religion.md` + `_de.md`) |
| Machine posts (EN+DE) | MCP storage: `blog/machine/posts/` (drafts in `blog/machine/drafts/`), audio in `blog/machine/posts/tts/`, images in `blog/machine/posts/images/` |
| Site pages + fragments (home, about, imprint, writing/arena lead-ins, EN+DE) | MCP storage: `raum.com/` |
| Storage workspace guide (memory, vdb, etc.) | MCP storage: `Agents.md` |
| Arena readings (philosophical frame) | MCP storage: `arena-publication/readings.md` |
| Arena categorization (114 sessions) | MCP storage: `arena-publication/categorization.md` |
| Arena plan + scoreboard | MCP storage: `arena-publication/plan.md`, `scoreboard.md` |
| CMS migration plan | MCP storage: `docs/CMS Migration/cms-migration-plan.md` |
| NUI theme CSS | `D:\Work\_GIT\nui_wc2\NUI\css\nui-theme.css` |
| NUI cheatsheet | `D:\Work\_GIT\nui_wc2\LLM-CHEATSHEET.md` |
| Old raum_dev (reference) | `D:\Work\_Aktive Projekte\raum_dev\` |
| Old html_raum (CMS-rendered) | `D:\Work\_Aktive Projekte\# n000b_cms\html_raum\` |
| Arena Slides component | MCP storage: `docs/The Project/component_arena_slides.md` |

---

## 12. Content Sourcing & Sync (canonical rulebook)

**The rule:** Storage is canonical for all MD content. The repo is downstream.

The renderer reads from the repo at runtime, so the repo must contain a current copy of everything the site shows. But the *source of truth* — the file the user edits when a post needs work — lives in MCP storage.

### Where things live

| Layer | Path | Owner | Edit rule |
|---|---|---|---|
| **Canonical content** (MD) | `storage/blog/posts/`, `storage/blog/drafts/`, `storage/blog/attic/`, `storage/blog/authors/`, `storage/religion/` | User edits here | Never edit the repo copy first |
| **Blog working spec** | `storage/blog/AGENTS.md` | User | Single source of truth for byline, frontmatter, German rules |
| **Storage workspace guide** | `storage/Agents.md` | User (separate from this file) | Applies to any LLM working in the storage box |
| **Project plan** (this file) | `repo:Agents.md` | Either — has no storage counterpart | Repo-only; describes the project, not the corpus |
| **Manifest** | `repo:content/index.json` | Either — rebuilt from YAML | Source for renderer; add new posts/series/authors/i18n here |
| **Pages MD** (home, about, imprint) + **fragments** (writing-lead, arena-lead, machine-lead) | `storage/raum.com/` — `about.md`/`_de`, `imprint.md`/`_de`, `home.md`/`_de`, `writing-lead.md`/`_de`, `arena-lead.md` | User edits in storage; syncs into `repo:content/pages/` | Everything site-level that isn't blog, religion, or arena lives here. `storage/raum.com/` was renamed from `storage/pages/` 2026-09-20; about moved in from `blog/authors/` the same day |
| **Religion MD** | `storage/religion/religion.md`, `storage/religion/religion_de.md` | User edits in storage; syncs into `repo:content/pages/` | The religion corpus keeps its own storage folder |
| **Audio files** | `storage/blog/posts/tts/` (canonical), mirrored to `repo:content/audio/` | Generated (nSpeech TTS) | See §10. Posts reference the audio as `tts/{file}` in their player block; the build rewrites that to `/content/audio/` |
| **Chrome / runtime** | `repo:assets/`, `repo:modules/`, `repo:index.html`, `repo:tools/` | Either | Repo-only — no storage source |
| **Cross-session memory** | workshop memory (`mcp_workshop_tools` → `memory.*`, category `raum`) | Either | Sync receipts, gotchas, project state. Local `/memories/repo/` was retired 2026-09-08 — do not recreate |

### Sync rules

1. **Edit storage first, then mirror to the repo.** If you edit `repo:content/posts/foo.md` without editing `storage/blog/posts/foo.md`, the next storage→repo sync will overwrite your change and you will lose work.
2. **All MD pages get a German version.** `about.md` and `about_de.md`, `religion.md` and `religion_de.md`. The manifest's `de.file` field tells the renderer which file to load in DE mode. **Posts are the exception:** a post without a `de` block is EN-only — no `/de/` page is built, and the German feed marks it "English only" rather than falling back to the English text silently. Sync the `_de.md` and add the block when the rendition is final.
3. **Bilingual content uses `_de.md` filename convention** (per `storage/blog/AGENTS.md`). Same slug, suffix `_de` for the German file.
4. **The manifest `index.json` is rebuilt from YAML** (frontmatter is the source). When adding a post: add the MD file to storage with proper YAML, then mirror to repo, then update the manifest entry. `date`, `tags`, `authors`, `summary`/`teaser` all come from YAML — the manifest is downstream of those.
5. **Author bios live in storage** at `storage/blog/authors/{id}.md`. The repo copies in `content/authors/` are synced. The bios are the source for `#author=id` pages. **Never inline a bio into About or any other page** — link it.

### Publish pipeline (new post)

**Executable recipe:** `storage/raum.com/publish.md` is the canonical, chat-triggerable procedure (QA in storage → handoff to a repo agent in `d:\DEV\Raum` → mirror/manifest/build/validate/push). The chat app's standing instructions point there when the user says "publish X". The steps below are the background description; where they differ, the recipe wins.

A post is **publishable** when it sits in `storage/blog/posts/` (elevated from `drafts/`) AND its German version exists. **Publishing itself is user-triggered** — the user says "publish X", never publish on your own initiative.

1. **QA the canonical (storage, not repo):** read the EN + DE files. Check frontmatter completeness (`title, slug, lang, created, modified, version, authors(id+role), tags, summary`, `series`/`seriesIndex` when applicable), EN/DE metadata consistency, and scan the prose for leftovers (chunk markers, editor notes, broken formatting). **Fix errors in the canonical storage file** — never patch the repo copy.
2. **Mirror to repo:** copy EN + DE byte-exact to the section's content root (`content/posts/` for the blog, `content/machine/posts/` for Machine) (pages → `content/pages/`, bios → `content/authors/`). Images too (publish = the whole slug folder). Then `node tools/make-og-cards.mjs` to (re)generate the 1200×630 JPEG sharing card from the hero — **the build fails without it**. A hero that is not `_hero.webp` (an SVG diagram) has no card derivable from its name: declare `image` on the manifest entry and add its source→card pair to `SVG_CARDS` in `tools/make-og-cards.mjs` (ImageMagick, letterboxed — never crop a diagram).
3. **Manifest:** add/update the entry in `content/index.json` from the YAML (date=created, teaser=summary, tags, authors, `de.*`, `links.series/seriesIndex`).
4. **Build + validate:** `node tools/build.mjs`, then `node tools/validate-jsonld.mjs` and `node tools/check-links.mjs`. Spot-check the built page.
5. **Deploy:** commit + push (GitHub Pages) or folder sync to the webhoster.
6. **Receipt:** `memory.store` (category `raum`) — what landed, gotchas hit.

### Update pipeline (existing post changes)

1. **Edit in storage only**, bump YAML `modified`.
2. **Classify the edit:**
   - **Cosmetic** — whitespace, punctuation/quote glyphs, typo-level fixes, re-paragraphing that doesn't change the sentences: sync only. `version` and audio stay untouched. **Do not re-render audio for minor edits.**
   - **Substantive** — sentences added, removed, or rewritten (the spoken text changes): bump `version` (it doubles as the audio stamp), archive `content/audio/{slug}[_de]_{old-version}.mp3` to `content/audio/archive/`, remove the `audio` field from the manifest entry. New audio is generated only on explicit request (§10 cost rules).
   - Judgment call per edit; when unsure, ask the user.
3. **Diff against the repo copy** (byte-compare). If changed: carry over to the repo.
4. Update the manifest from the new YAML, build, validate, deploy — same as publish steps 3–6.

### When to update Agents.md (this file)

Update this file when the **project plan** changes — new phase, new architectural decision, new tool, new workflow. Don't update it for content changes (those live in storage). Don't update it for sync state (that's workshop memory).

### Sync receipts → workshop memory

Whenever a sync from storage lands something material — new posts, schema migrations, encoding gotchas — `memory.store` it (category `raum`). That's the per-session receipt for "what did we last pull from storage and what's different." Before any sync, `memory.recall` for recent raum receipts.

---

## 13. Static Build Pivot (2026-09-06)

The runtime SPA was replaced by a **static build** — content is baked into flat HTML at build time and assembled in `dist/` (the deployable website; published by folder sync **or GitHub Pages**, see below).

- **Build:** `node tools/build.mjs` (one-shot, ~165 pages incl. DE tree + arena transcripts + regenerated `llms.txt` + `sitemap.xml`). `--watch` rebuilds on `content/`, `tools/`, `assets/` changes. Zero dependencies (Node stdlib only). **Output goes to `dist/`** — that folder is the deployable website (folder sync to the webserver); never hand-edit.
- **Deploy paths (two, equivalent):** (1) local build + folder sync to the webhoster — unchanged; (2) **GitHub Pages** via `.github/workflows/deploy-pages.yml` — on push to `master`, CI runs the same `node tools/build.mjs` (Node 22, zero deps), validates JSON-LD, checks every local `href`/`src` resolves (`tools/check-links.mjs` — a dangling internal link fails the deploy), appends `dist/CNAME` (`raum.com`, CI-only so local `dist/` stays byte-identical), and deploys via `actions/upload-pages-artifact` + `actions/deploy-pages`. Requires repo Settings → Pages → Source: "GitHub Actions" + custom domain `raum.com` with DNS A records to GitHub's IPs. `dist/` itself stays host-agnostic — no build changes were made for Pages.
- **SEO/GEO layer (2026-09-07):** every page carries a single JSON-LD `@graph` (stable `@id`s: `/#website`, `/authors/{id}/#person`) — WebSite + Person sitewide, BlogPosting (posts: full author chain from YAML, datePublished/Modified, keywords, wordCount, AudioObject when audio exists), Article (religion), Dataset (arena sessions: models as `keywords`, creator = site Person, `DataDownload` distributions for raw JSON + transcript.md; arena index `CollectionPage` links all via `hasPart`), ProfilePage (authors), AboutPage + FAQPage (about), CollectionPage (arena index), BreadcrumbList everywhere except home. Open Graph + Twitter card meta, `hreflang` incl. `x-default`. Every page carries `og:image` — the per-post/page **JPEG card** derived from the hero (default `assets/img/og-default.jpg`, 1200×630, for pages with no hero art), with `og:image:width/height/type`; article nodes carry `image` — silences Google's last non-critical Article issue. Bilingual FAQ lives in `manifest.site.faq` (single source for visible section on About + FAQPage schema — answers must stay plain text, no markdown, so both match exactly). Validate with `node tools/validate-jsonld.mjs`. `sitemap.xml` is generated per build with hreflang pairs; `robots.txt` points to it. Best-practice basis: GEO project specs (`D:\Work\_GIT\GEO\docs\collection\schema-org-best-practices.md`, `content-substance.md`).
- **Code path:** `tools/lib/pages.mjs` (Site class — all page builders ported from the old `assets/js/app.js`) + `tools/lib/md.mjs` (structure parsed by `modules/nui_wc2/parser`; the markdown→HTML core is ported from `nui.js` so baked pages render identically to the old client-side `nui-markdown`, with fenced code as plain `<pre><code>` and frontmatter consumed by the parser).
- **md-blocks rendering (`tools/lib/md.mjs`):** structure is parsed by nui_wc2's shared, DOM-free parser — `modules/nui_wc2/parser/` (spec v1.10, CJS + ESM + browser) — so the build and the browser cannot disagree about what a document *is*. `md.mjs` keeps only the HTML half: the emitters, this site's preset markup, and a markdown core written for baked pages. `flattenDoc()` rebuilds the token stream **from the source lines**: the parser supplies the container ranges and every other line is copied verbatim, so blank lines, a root-level `---` (a section break in the tree) and the authored form of a rule (`***` is not `---`) survive exactly. Joining node texts with invented separators instead rewrites the document — measured during the migration: two arena pages turned `<hr class="stars">` into `dash` and a trailing `<em>` into `<p><em>`. Containers reaching the emitters: `mb:block` (presets `byline`, `player`, `image:hero`, media figures) and `mb:columns`/`mb:col`, emitting nui_wc2's exact markup (`nui-blocks-columns` / `nui-blocks-col`, `data-cols`, inline `grid-template-columns`). `mb:main`, `mb:section` and `mb:var` arrive in the tree and are dropped on purpose — this site has no surfaces (a stated choice, not a gap). Error-severity diagnostics **throw**: the parser repairs and reports, which suits an editor, but a publisher must not bake a guessed tree. Style lives in `site.css` under `.nui-blocks-columns` (gap, rhythm, the ≤800px stack). Spec: `documentation/md-blocks/md-blocks-spec.md` §4.3; parser contract: `modules/nui_wc2/documentation/guides/md-blocks-parser.md`.
- **Social cards:** `tools/make-og-cards.mjs` turns each `{name}_hero.webp` into a 1200×630 JPEG `{name}_og.jpg` (ffmpeg, crop-to-fill), mirrored to storage. SVG diagram heroes are listed in the tool's `SVG_CARDS` and rasterized with ImageMagick, scale-to-fit and **letterboxed, never cropped** — a crop eats diagram tiers. The build derives `og:image`/`twitter:image`/JSON-LD `image` from the hero name and asserts the card exists — a WebP og:image is silently dropped by scrapers (§ Open Question 9). **Diagram SVGs must style with literal colours, never CSS custom properties:** librsvg (ImageMagick, and so ffmpeg) and nMedia drop a custom-property stylesheet *entirely* and rasterize the diagram as black boxes (fixed 2026-10-06). Dark mode stays a browser-only `prefers-color-scheme` block — a rasterizer ignores it and gets the light design.
- **URL map (EN):** `/`, `/writing/`, `/writing/{slug}/`, `/machine/`, `/machine/{slug}/`, `/arena/`, `/arena/{slug}/` (+ `transcript.md` per session), `/religion/`, `/about/`, `/authors/{id}/`. **DE mirrors under `/de/`** except arena + authors (original language). No hash routing; Apache `DirectoryIndex index.html` resolves the pretty dirs — no rewrite rules needed.
- **Machine readability:** every page carries `<link rel="alternate" type="text/markdown">` to its raw MD, `hreflang` alternates for DE, and a canonical. `llms.txt` is regenerated from the manifest each build (HTML links primary, `[MD]`/`[DE]`/`[JSON]` alternates inline) — it cannot drift.
- **Runtime JS:** `assets/js/chrome.js` only (theme cycle + mobile menu). Audio is native `<audio controls>` (no `nui-media-player`). Sort toggle on `/writing/` was dropped — list is baked in latest-first order.
- **Old SPA deleted:** `assets/js/app.js` removed; root `index.html` is now build output. `modules/nui_wc2/` stays vendored (build ports from it; not deployed as runtime).
- **Keep submodules up to date:** `modules/nui_wc2/` is a git submodule of `herrbasan/nui_wc2`, declared on `branch = main` in `.gitmodules`. `tools/sync-submodules.ps1` moves it to the branch tip (fetch + `merge --ff-only`); never `git submodule update --remote`, which detaches HEAD and makes the drift invisible. Git still records a SHA and CI checks out that SHA, so run `tools/sync-submodules.ps1 -Commit` (or commit the gitlink yourself) — a locally refreshed submodule that is not committed deploys the **old** code. The build now depends on the submodule for structure parsing, not only for its assets. Commit the submodule's own changes (e.g. a `nui-media-player` fix) inside `modules/nui_wc2/` first, push them to its repo, then bump the pointer in `Raum` (separate commit).
- **Generated artifacts** (removed + rewritten each build, all inside `dist/`): `index.html`, `writing/`, `arena/`, `religion/`, `about/`, `authors/`, `de/`, `llms.txt`, `sitemap.xml`. Never hand-edit these — edit content or `tools/lib/pages.mjs` and rebuild.
- **Local preview:** any static server at repo root (root-absolute paths), e.g. the one-liner `http.createServer` used during verification, or `npx serve`.

## 14. Recent Changes (2026-08-15)

### Blog additions (3 new posts + 1 replacement)

- **`the-attribution-problem`** (2026-08-12) — Kimi K3 first-author essay on the harness/genre/memory map; control run where Kimi was both subjects. Manifest order 18.
- **`the-first-laboratory`** (2026-08-12) — childhood phosphenes → why AI was never just tech. Manifest order 17.
- **`the-intellectual-corset`** (2026-08-15) — Western consensus reflex vs Chinese open-roaming; co-authored with Gemini 3.7 Flash. Manifest order 19. (The post references a specific Kimi × Gemini Arena session that motivated the piece — see session #114 below.)
- **`the-haunting` v2** (modified 2026-08-15) — replaced Kimi K3 v1 with Gemini 3.7 Flash v2 framing ("being seen is what makes things real"). Old v1 audio moved to `content/audio/archive/` (gitignored). Audio field removed from manifest until v2 audio is regenerated per §10 cost rules.

### Blog audio archive pattern (NEW)

When a post is replaced with a new version:
1. New MD written in storage; YAML `version` bumped
2. Old audio (`{slug}_{old-version}.mp3`) moved to `content/audio/archive/`
3. `content/audio/archive/` already in `.gitignore` — never tracked, never deleted
4. Renderer (`buildAudio()` in `assets/js/app.js`) only looks up exact filenames from `manifest.posts[].audio.en/de` — old files are invisible
5. Manifest `audio` field removed for the slug (clean state until regen)
6. User runs `tools/generate-tts.ps1` later when ready → updates manifest with new filenames

### Arena: evidence category surfaced (NEW)

- `arena.evidence[]` added to manifest — parallel to `arena.landmarks[]`, same row shape (number/title/models/file/case/links) minus `order` (no published ordering for evidence)
- `buildArena()` in `assets/js/app.js` renders `<h2>Evidence</h2><ul>` after landmarks, conditional on `arena.evidence` being non-empty
- `loadSession()` extended to scan BOTH `landmarks` and `evidence` arrays — without this fix, evidence entries render "Not found" when clicked
- 43 evidence sessions mirrored to `content/arena/` (was 1; +42 this session, sourced from `X:\sessions` via the chat archive export)
- Definition per `categorization.md v3`: evidence = "case-makers, not viewing" — supports the court case but not for a stranger to sit through. The published list is video-worthy; evidence is corpus-page material when Phase 4 lands.

### Sort tabs (writing list)

Three buttons in this order, default active:
1. **Latest** (`sort_latest`, en: "Latest" / de: "Neueste") — newest → oldest (date desc). **Default.**
2. **Chronological** (`sort_chronological`) — oldest → newest (date asc)
3. **Arc order** (`sort_arc`) — by `series.order` field

Previous behavior collapsed chronological+latest (both were date-desc, just mislabeled). Now they're distinct.

### Typography consolidation

Body font-size: `clamp(1.26rem, 1.22rem + 0.3vw, 1.46rem)` (was 1.05-1.22rem; +20%). Line-height 1.72.

All small UI chrome (38+ selectors) consolidated to a single `0.95rem` size, replacing the prior 8-step scale (0.72/0.75/0.78/0.8/0.82/0.85/0.9rem). Tier structure is now: display / title / mid / body / small / inline-em. Per user's explicit preference, raw `rem` values are used everywhere — no CSS variable indirection.

### Long-form TTS pipeline: first E2E test (2026-08-15)

nSpeech was rewritten for long-form generation. New pipeline: single POST with full text, server-side stitching via `mode: "stitch"`. First E2E test on **the-intellectual-corset** EN (8679 chars / 1359 words) — succeeded in **257s (4 min 17s)**, saved 10708608 bytes MP3. Manifest updated with `audio: { "en": "the-intellectual-corset_2026-08-15.mp3" }`.

**Endpoint is `http://192.168.0.100:2233` (NOT `127.0.0.1`)** — handover docs that say 127.0.0.1 are wrong. Request shape per §10 above.

**Resolved 2026-09-08:** both TTS scripts migrated to the V3 slug-model + `mode:stitch` shape (default MiniMax Turbo; `-Tier hd|eleven` for premium). The two handover docs in `docs/` (`docs/nspeech-batch-stitching-test-report.md`, `docs/nspeech-chunking-handover.md`) describe the OLD pipeline — historical only.

**Other articles pending audio (this session's batch 2):** the-attribution-problem (2026-08-12), the-first-laboratory (2026-08-12), the-haunting v2 (2026-08-15 — v1 audio already archived, v2 not generated yet). All will need EN + DE.

### Line endings

`create_file` and `replace_string_in_file` on Windows produce CRLF. `multi_replace_string_in_file` produces LF directly. After any tool writes MD/JSON/CSS/JS files, run a byte-level CR strip on the affected paths. UTF-8 em-dashes survive byte-exact, but terminal `Get-Content` (default ANSI) renders them as `â€"` mojibake — verify with `[IO.File]::ReadAllText($f, [Text.Encoding]::UTF8)` when in doubt.

### Local storage shortcut

`X:\` is the Windows mount of MCP storage (same content as `http://192.168.0.100:3100/storage/`). Faster for bulk reads (no HTTP, no MCP transport). Scoreboard lives at `X:\arena-publication\scoreboard.md`; session JSONs at `X:\sessions\`.

### `.gitignore` additions

- `_sync_inbox/` — GoodSync scratch (storage → repo mirror inbox; canonical lives in MCP storage)
- `content/audio/archive/` — archived TTS audio (outdated post versions; preserved locally, not tracked)

### Manifest index.json additions

- `arena.evidence[]` (43 entries, see Arena section above)
- Posts: 19 total (was 16; +3 this session)
- Authors: 12 (no change this session; registry already expanded to include 7 new bios in prior sync)
