# 漢字帳 (Kanji Book)

Standalone copy of the claude.ai artifact https://claude.ai/artifact/UJAHtXN2zDVX8FTGpFmzAN
(v1.29): the JLPT kanji by level plus a Kanjibook list, each with keyword, meanings, on/kun
readings, parts, example words, animated stroke order and a mnemonic story, and the grid, list,
recite, study and draw views.

## Run

Live: https://savant97.github.io/kanji-book/ (GitHub Pages).

Locally:

```bash
npx serve .            # or: python -m http.server 8000
```

Open the printed `http://localhost:...` address. Everything is inside `index.html`; the page
needs the network only for the Noto fonts (Google Fonts) and falls back to system fonts without it.

## What differs from the claude.ai version

- **Storage is per browser.** Inside claude.ai, stories, "known" marks and the review schedule
  are saved to the account and shared between devices. Here they live in this browser's
  `localStorage` only (keys starting with `kanjicho`), so each browser and device keeps its own,
  and clearing site data erases them.
- **No Claude-written stories.** The "Write with Claude" button exists only inside claude.ai;
  here it stays hidden and stories are written by hand.
- The "all words" link on a kanji sheet points to another private claude.ai artifact and opens
  only for its owner.

The file is the artifact's page unchanged: it detects the missing claude.ai runtime by itself.

`strokes.json` is the full KanjiVG stroke set the page was built from. Since v1.16 the drawings
are embedded in `index.html`, so the page does not load this file; it is kept as the data source.

## Source of truth

The artifact is still edited on claude.ai. Before changing this copy, re-download the live
version and diff, so neither side loses edits.

## Data credits

- Stroke order: KanjiVG (c) Ulrich Apel, CC BY-SA 3.0, https://kanjivg.tagaini.net
- Kanji meanings and readings: KANJIDIC via davidluzgouveia/kanji-data (MIT)
- JLPT levels: Tanos JLPT kanji lists by Jonathan Waller
