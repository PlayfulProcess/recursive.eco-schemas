# recursive.eco Grammar Commons

A commons for symbolic systems — tarot decks, I Ching interpretations, astrology sets, sequences, and anything else you want to contemplate.

These grammars work with [recursive.eco](https://recursive.eco). Anyone can create, fork, and share them.

## Work in progress

This is a work in progress. I published it mainly so the pages could be served, and it isn't
finished. Contributors are welcome: open an issue or send a pull request, however small.

The idea behind [recursive.eco](https://recursive.eco) is a hypothesis, not a claim: that we may
need to learn together how to create the conditions for recursive eco-improvement, rather than
race toward recursive self-improvement.

If your work appears here and you'd like it featured differently, removed, or given a shelf of
your own, please write to pp@playfulprocess.com.

## Where things live now (Dec 17 2026)

This repo started as the home of every grammar. The big families have since moved to repos of
their own (the first four are also channels on recursive.eco, synced with it both ways):

| Family | Repo | Site |
|---|---|---|
| Tarot | [recursive-tarot](https://github.com/PlayfulProcess/recursive-tarot) | [tarot.recursive.eco](https://tarot.recursive.eco) |
| I Ching | [recursive-iching](https://github.com/PlayfulProcess/recursive-iching) | [iching.recursive.eco](https://iching.recursive.eco) |
| Astrology | [recursive-astrology](https://github.com/PlayfulProcess/recursive-astrology) | [astro.recursive.eco](https://astro.recursive.eco) |
| AI and learning | [recursive-learning](https://github.com/PlayfulProcess/recursive-learning) | [learning.recursive.eco](https://learning.recursive.eco) |
| Kids' books | [recursive-kids-stories-club](https://github.com/PlayfulProcess/recursive-kids-stories-club) | |

Edit a deck or book in its own repo; the copies here of those families are an archive. This repo
keeps the grammar format (`GRAMMAR_FORMAT.md`, the canonical copy) and the grammars that have no
other home.

## Printable Alice in Wonderland Chapter Books

Twelve illustrated chapter books of Lewis Carroll's complete original text in ALL CAPS, with 105 public domain illustrations from 10+ artists (1864-1933). Print at home, fold in half, read to your kids.

**Browse the booklets:** open [`grammars/alice-5-minute-stories/booklets/index.html`](grammars/alice-5-minute-stories/booklets/index.html) in your browser.

**How to print:**
1. Open a chapter booklet from the index
2. Press **Ctrl+P** (or **Cmd+P** on Mac)
3. Set orientation to **Landscape**
4. Set margins to **None**
5. Turn on **Background graphics**
6. Print double-sided (flip on short edge) if available
7. Fold each sheet in half — you have a picture book!

**How to regenerate** (requires Node.js):
```bash
node scripts/generate-alice-booklets.mjs
```

Reads from `grammars/alice-in-wonderland-chapter-book/grammar.json` and generates HTML booklets in `grammars/alice-5-minute-stories/booklets/`.


## Quick Start

The fastest way to create a grammar:

1. **Experience one first** — Go to [flow.recursive.eco](https://flow.recursive.eco), draw a card or cast a hexagram
2. **Copy it** — Click "Copy to My Grammars" on any grammar you like
3. **Edit** — Change the interpretations to match your perspective
4. **Export** — Use "Export to Commons" to get the JSON

Or, to create from scratch or from a source text, see the [AI-assisted creation guide](#creating-grammars-with-ai) below.

## Grammar JSON format — the canonical reference

**[📖 GRAMMAR_FORMAT.md](GRAMMAR_FORMAT.md)** documents the complete
shape of a grammar JSON file. Read it first if:

- You are writing a grammar by hand or with AI assistance
- Your grammar won't load in the viewer or editor
- You are working with timestamped video clips (`performance` object)
- You are unsure which `grammar_type` to use
- You see a top-level `emergences[]` array somewhere and want to know
  why it doesn't work

The other docs in this repo (`CLAUDE.md`, `CONTRIBUTING.md`,
`schemas/SCHEMAS_GUIDE.md`) describe pieces of the format; that one
is the single source of truth.

## Repository Structure

```
grammars/       # ALL grammars — flat, one folder per grammar (no categories)
seeds/          # Raw source texts (public domain downloads, the compost heap)
schemas/        # Reference structures (tarot templates, I Ching mappings, astrology tables)
scripts/        # Build tools (download, validate, generate manifest)
plan/           # Vision, pipeline, build logs, grammar ideas
manifest.json   # Computed index of all grammars (run: python3 scripts/generate_manifest.py)
```

Grammars aren't sorted into categories — the Dhammapada isn't a "classic" and Aesop isn't "for kids." Each grammar is a self-contained monad; metadata inside it determines how the library surfaces it.

## Grammar JSON Format — The Unified Items Standard

Every grammar is a JSON file using the **unified nodes format** (grammar format v2). This is the current standard — the editor always saves with a `nodes[]` array containing flexible `sections: Record<string, string>`.

```json
{
  "_grammar_commons": {
    "schema_version": "1.0",
    "license": "CC-BY-SA-4.0",
    "license_url": "https://creativecommons.org/licenses/by-sa/4.0/",
    "attribution": [
      { "name": "Your Name", "date": "2026-01-29", "note": "Original creator" }
    ]
  },
  "name": "My Grammar",
  "description": "What this grammar offers",
  "grammar_type": "tarot",
  "creator_name": "Your Name",
  "tags": ["tag1", "tag2"],
  "cover_image_url": "https://...",
  "nodes": [...]
}
```

### Unified Format vs Legacy Format

Both formats work — the system handles both automatically.

**Unified nodes format (current standard, grammar format v2 since Oct 2026):** The editor always saves with a `nodes[]` array, using flexible `sections: Record<string, string>`. This is what all new grammars use. The `grammar_type` can be `'custom'`, `'astrology'`, `'tarot'`, `'iching'`, etc.

**Legacy `interpretations[]` arrays still work.** The loading code (e.g., in AstrologyOracle) checks three fields in order:

1. `_unified_items` (old field name from early unified migration)
2. `nodes` (current standard)
3. `interpretations` (legacy fallback)

If it finds unified items, it converts them on-the-fly via `convertUnifiedToInterpretations()` which maps flexible sections (`Story`, `Light`, `Shadow`, `Core Meaning`, `Interpretation`, `Mantra`, etc.) into the fixed interpretation fields. It also handles Vedic/Jyotish tradition names (`graha`→planet, `rashi`→sign, `bhava`→house) via `metadata.english_name`.

**Bottom line:** You don't need to worry about format — unified is the way forward, `custom` grammar_type is fully supported, and the astrology viewer will convert either format when looking up interpretations.

### Grammar Type

`grammar_type` determines how Flow renders your grammar when someone uses it for a reading. All types use the same unified `nodes[]` format.

| Value | Flow renders it as | Notes |
|-------|-------------------|-------|
| `"tarot"` | Card oracle — draw cards, get interpretations | Expects card-style items |
| `"iching"` | Hexagram oracle — coin toss, changing lines | Expects 64 hexagrams with line data |
| `"astrology"` | Birth chart integration | Expects planets, signs, houses |
| `"custom"` | Sequence/general viewer | Fully supported — browse, read, explore |

If you set `grammar_type: "iching"` but your grammar doesn't have 64 hexagrams with line data, the I Ching oracle won't work. Match the type to your content.

The `custom` type is not a second-class citizen — it's fully supported for chapter books, poetry collections, video sequences, folk tales, courses, and anything else that doesn't need oracle integration.

### Nodes

Each node in the `nodes` array represents one element — a card, hexagram, planet, video, chapter, etc.

```json
{
  "id": "the-fool",
  "name": "The Fool",
  "symbol": "🃏",
  "sort_order": 0,
  "category": "major_arcana",
  "sections": {
    "Interpretation": "The beginning of all journeys...",
    "Reversed": "Fear of the unknown...",
    "Summary": "Innocence, new beginnings"
  },
  "keywords": ["beginning", "innocence", "leap"],
  "questions": ["What would you do if you weren't afraid?"],
  "quotes": ["The journey of a thousand miles begins with a single step"],
  "image_url": "https://upload.wikimedia.org/...",
  "metadata": {}
}
```

**Required fields:**
- `id` — Unique, lowercase, hyphenated (e.g., `"the-fool"`, `"hexagram-01"`, `"sun"`)
- `name` — Display name
- `sort_order` — Position in sequence (0, 1, 2...)
- `sections` — Object with string key-value pairs for all content

**Optional fields:**
- `symbol` — Unicode character (♈, ☰, ☉, etc.)
- `category` — Grouping label (see [Categories](#categories) below)
- `parts` — Array of node IDs this node is made of (emergences; see below)
- `keywords` — Array of strings
- `questions` — Reflective prompts
- `quotes` — Short quotes (max 125 chars each, auto-formatted with quotation marks in viewers)
- `image_url` — Direct URL to image (Wikimedia Commons works best)
- `metadata` — Object for structured data (numbers, booleans, short strings)

### Sections — Flexible by Design

Sections are `Record<string, string>` — you can add any key you want and the viewer will display it. This is the heart of the unified format: your section names are your own. A tarot grammar might use `Interpretation` and `Reversed`, while a chapter book uses `Story` and `For Young Readers`, and a Vedic astrology grammar uses `Karakatvas` and `Mantra`.

Flow's oracle components look for **specific keys** to populate dedicated UI elements, but any section key you add will be displayed in the detail view.

**Tarot grammars:**

| Section Key | Used For |
|------------|----------|
| `Interpretation` | Main card meaning (falls back to `Summary`) |
| `Summary` | Brief overview, shown as subtitle |
| `Reversed` | Reversed meaning |
| Any other key | Displayed as additional sections in detail view |

Flow also highlights sections with "affirmation" or "question" in the title with special formatting.

**I Ching grammars:**

| Section Key | Used For |
|------------|----------|
| `Judgment` | The Judgment text |
| `Image` | The Image text |
| `Interpretation` | Overall meaning (falls back to `Core Meaning`) |

**For I Ching line readings**, Flow supports three formats (checked in this order):

1. **`lines` property** (preferred) — structured object on the item:
   ```json
   {
     "id": "hexagram-01",
     "lines": {
       "1": "Hidden dragon. Do not act.",
       "2": "Dragon appearing in the field.",
       "3": "The superior person is active all day.",
       "4": "Wavering flight over the depths.",
       "5": "Flying dragon in the heavens.",
       "6": "Arrogant dragon will have cause to repent."
     }
   }
   ```
2. **`lines` as array** — `[{ "position": 1, "meaning": "..." }, ...]`
3. **`Lines` section** (fallback) — a single text block parsed via regex:
   ```json
   "sections": {
     "Lines": "Line 1: Hidden dragon. Do not act.\nLine 2: Dragon appearing in the field.\n..."
   }
   ```

**Important:** Individual section keys like `"Line 1"`, `"Line 2"` etc. will display in the grammar viewer but will **NOT** be available in Flow's I Ching changing line feature. Use the `lines` property or the combined `Lines` section format above.

**Astrology grammars:**

| Section Key | Viewer Maps To |
|------------|----------------|
| `Interpretation`, `Description`, `Story`, `Meaning`, `Summary` | Main description |
| `Shadow` | Shadow expression |
| `Light` | Light expression |
| `Archetype`, `Nature` | Archetypal description |
| `Karakatvas`, `Significations` | Significations |
| `Affirmation`, `Mantra` | Affirmation/practice |
| `Questions` | Reflective prompts |
| `Invitation` | Invitation text |

### Categories

Categories group items within a grammar (e.g., "major_arcana" vs "minor_arcana", "planet" vs "sign").

**For tarot and I Ching:** Categories are informational only. The viewers display them as filter pills but don't change rendering behavior.

**For astrology:** Categories control how the viewer sorts items into sections (planets tab, signs tab, houses tab). The astrology viewer maps category names to roles:

| Category Name | Viewer Role | Where It Appears |
|--------------|-------------|------------------|
| `planet` | planet | Planets tab |
| `sign` | sign | Signs tab |
| `house` | house | Houses tab |
| `aspect` | emergence | Yogas/Aspects tab |
| `graha` | planet | Planets tab (Vedic) |
| `rashi` | sign | Signs tab (Vedic) |
| `bhava` | house | Houses tab (Vedic) |
| `nakshatra` | nakshatra | Nakshatras tab (Vedic) |
| `yoga`, `drishti` | emergence | Yogas/Aspects tab |

**Custom category mappings:** If you use non-standard category names, add `_category_roles` at the grammar root:

```json
{
  "_category_roles": {
    "my-custom-planet-name": "planet",
    "my-custom-sign-name": "sign"
  }
}
```

### Emergence Levels

Nodes form layers of meaning. A node's level (its depth) is not stored: it is computed from `parts` (a node with no parts is level 1; otherwise 1 + its deepest part):

- **Level 1** — Base items (a card, a planet, a hexagram)
- **Level 2** — Emergent combinations (a spread, a yoga, an aspect)
- **Level 3** — Meta-categories (organizing principles across L2 items)

```json
{
  "id": "sun-in-aries",
  "name": "Sun in Aries",
  "parts": ["sun", "aries"],
  "category": "placement",
  "sections": {
    "Interpretation": "The pioneer spirit..."
  }
}
```

Emergent nodes must include `parts` — an array of IDs referencing the nodes they combine, in order. These IDs must exist in the grammar. There is no `level` field.

All levels are displayed in the grammar viewer with level badges (L2, L3). Users can filter by level.

### Metadata vs Sections

**Sections** are for longer text content — interpretations, stories, meanings, commentary.

**Metadata** is for brief, structured data — numbers, dates, booleans, short identifiers.

```json
{
  "sections": {
    "Interpretation": "A long interpretation paragraph...",
    "Commentary": "Additional scholarly notes..."
  },
  "metadata": {
    "number": 1,
    "element": "fire",
    "planet": "mars",
    "chinese_name": "乾",
    "pinyin": "Qián",
    "trigram_above": "heaven",
    "trigram_below": "heaven",
    "youtube_video_id": "abc123",
    "duration_seconds": 180
  }
}
```

**Reserved field names** — Don't use these as section or metadata keys: `id`, `name`, `symbol`, `category`, `keywords`.

### Vedic Astrology Grammars

Vedic/Jyotish grammars should use the unified `nodes[]` format with `grammar_type: 'astrology'` (or `'custom'`). The `convertUnifiedToInterpretations()` function handles mapping Vedic categories automatically.

Each item needs a proper `category` (e.g., `'graha'`, `'rashi'`, `'bhava'`) and optionally `metadata.english_name` for Western chart matching:

```json
{
  "id": "surya",
  "name": "सूर्य (Surya)",
  "category": "graha",
  "sections": {
    "Interpretation": "The soul indicator, the king of the grahas...",
    "Karakatvas": "Soul, father, authority, vitality, government...",
    "Mantra": "Om Suryaya Namah"
  },
  "metadata": {
    "english_name": "Sun"
  }
}
```

The astrology viewer matches Vedic items to Western chart positions via `metadata.english_name`, so `"Sun"` in metadata connects `surya` to the Sun position in a birth chart.

## Creating Grammars with AI

The most effective workflow for creating grammars from source texts uses two tools together:

### 1. NotebookLM — Understand Your Source

[NotebookLM](https://notebooklm.google.com/) is Google's research assistant. It only uses sources you provide — no hallucination from training data.

1. Upload your source (PDF, text, URL) to a new notebook
2. Ask it to analyze the structure: "How is this text organized? What patterns repeat?"
3. Extract themes, categories, and section structure before generating JSON
4. Use the Audio Overview feature to hear a summary — it catches patterns you might miss

### 2. Claude Code — Generate the Grammar

[Claude Code](https://claude.ai/code) generates JSON files that follow the grammar format.

1. Fork this repository on GitHub
2. Open your fork in Claude Code
3. Point Claude to an existing grammar as a format reference
4. Provide your source text and ask it to generate in batches of 10-20 items

**Example prompt for a tarot deck:**

```
I have the text of "The Pictorial Key to the Tarot" by A.E. Waite.
Create a tarot grammar with all 78 cards.

For each card include:
- id, name, sort_order
- image_url from Wikimedia Commons (Rider-Waite deck)
- sections: Interpretation, Reversed, Summary
- keywords array

Start with the Major Arcana (22 cards).
Follow the format in grammars/rider-waite-smith-tarot/grammar.json.
```

**Example prompt for I Ching:**

```
Create an I Ching grammar with all 64 hexagrams.

For each hexagram include:
- id (hexagram-01 through hexagram-64), name, symbol (Unicode hexagram)
- sections: Judgment, Image, Interpretation
- lines property with readings for all 6 lines
- metadata: number, chinese_name, pinyin, trigram_above, trigram_below

Work in batches of 8 hexagrams. Follow the format in schemas/iching/summary-ai.
```

**Tips:**
- Always reference an existing grammar for format ("follow the format in...")
- Batch 10-20 items at a time for reliability
- Review each batch before continuing
- Use [Wikimedia Commons](https://commons.wikimedia.org/) for images (direct `upload.wikimedia.org` URLs)
- Validate JSON at [jsonlint.com](https://jsonlint.com/) before importing

For a full walkthrough, see the [Create Grammars with AI](https://recursive.eco/pages/courses/course-viewer.html?course=create-grammars-with-ai) course.

## Viewing Your Grammar

### In the Browser Viewer

Test your grammar directly from GitHub:

```
recursive.eco/pages/grammar-viewer.html?github=YOUR-USERNAME/recursive.eco-schemas/path/to/grammar
```

Short path (this repo):
```
recursive.eco/pages/grammar-viewer.html?github=grammars/rider-waite-smith-tarot
```

### Import to Your Account

1. Go to [offer.recursive.eco](https://offer.recursive.eco)
2. Click "New Grammar"
3. Use Import with your GitHub URL
4. Save as draft or publish

## Contributing

1. Fork this repository
2. Create your grammar in `grammars/<your-grammar-name>/grammar.json`
3. Test with the viewer URL above
4. Submit a pull request

See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

### Validation Checklist

Before submitting:

- [ ] Valid JSON (no trailing commas, unclosed brackets)
- [ ] Every item has a unique `id`
- [ ] All `parts` references point to existing node IDs
- [ ] `grammar_type` matches your content
- [ ] I Ching grammars: line data in `lines` property (not just individual section keys)
- [ ] Attribution metadata included
- [ ] File size under 1MB
- [ ] UTF-8 encoding

## Philosophy

- **Open Knowledge** — Symbolic systems belong to everyone
- **Community Care** — Credit sources and traditions
- **Respectful Practice** — Honor the cultural roots of these systems
- **Recursive Growth** — The people who use the infrastructure maintain and transform it

## License

This repository holds code and content, under different licences:

| What | Licence |
|------|---------|
| **The grammar format and the code** — `GRAMMAR_FORMAT.md` (the format spec), `scripts/` (including the validators `scripts/validate-grammar.mjs` and `scripts/validate.py`), `previews/*.py` and `*.html`, `plan/*.js`, `mcp-server/` (the MCP server and its worker), the root `index.html` and `package.json` | **Apache-2.0** — see [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE) |
| **Grammar content** — `grammars/`, `schemas/` (example and source grammars), `custom/`, `sequences/`, `creators/`, `astrology/`, `iching/`, `tarot/`, `previews/*.json`, `writing/`, `plan/*.md` | **CC-BY-SA-4.0** — see [`LICENSE-CONTENT.txt`](LICENSE-CONTENT.txt), unless a grammar's own `license` field says otherwise |
| **Source texts** — `seeds/`, `compost/`, `sources/` | Downloaded or quoted source material. Each keeps its own status (mostly public domain); none of it is relicensed here |
| **The names** "recursive.eco" and "Recursive", and the spiral logo | Not licensed — see [`TRADEMARKS.md`](TRADEMARKS.md) |

So the format is open for anyone to implement, including in closed software, while a grammar
written in it is content, and its `license` field is the licence of that content (default
**CC-BY-SA-4.0** — share alike with attribution). Images keep the status recorded for each:
public-domain images stay public domain.

All grammars in this repository are licensed under [Creative Commons Attribution-ShareAlike 4.0](https://creativecommons.org/licenses/by-sa/4.0/) unless the grammar says otherwise.

### What this means for different content types

| Content | Status | Notes |
|---------|--------|-------|
| **Symbolic systems** (tarot, I Ching, astrology) | Original interpretations are CC-BY-SA-4.0 | Traditional systems belong to the commons; your interpretations are your contribution |
| **Public domain texts** (Alice in Wonderland, Dhammapada) | Public domain source + CC-BY-SA-4.0 adaptations | The source text is free; your arrangement, illustrations, and commentary are licensed |
| **Music grammars** | See below | Special considerations for track metadata, lyrics, and translations |
| **Course grammars** | CC-BY-SA-4.0 | Educational content created by contributors |

### Music Grammars

Music grammars contain several types of content with different copyright status:

- **Track metadata** (artist names, album titles, durations) — Factual information, not subject to copyright
- **YouTube auto-captions** — Machine-generated approximations of lyrics, not reproductions of copyrighted lyrics. Used as a starting point for personal study.
- **User translations** — Original creative works by the contributor, licensed CC-BY-SA-4.0
- **User commentary and notes** — Original creative works by the contributor, licensed CC-BY-SA-4.0
- **Spotify/YouTube URLs** — Links for attribution and playback, not copyrighted content

Music grammars are tools for personal study, translation practice, and meaning-making. They do not redistribute copyrighted audio or official lyrics.

### The code

The grammar format, the scripts and `mcp-server/` in this repository are Apache-2.0 (above). The
recursive.eco platform itself — Flow (Create), its hosted MCP and the hosted API — is private and
not open source.
The viewers are planned for release under Apache-2.0 once they are extracted.
