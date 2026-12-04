# Granola Mindmapper

Turn [Granola](https://granola.ai) meeting notes, or any Markdown outline, into an interactive mind map. Everything runs locally: a single-page browser app for viewing and exporting maps, plus a small Python tool that converts the same outline into editable whiteboard diagrams.

## What's in the repo

| Path | What it does |
| --- | --- |
| `index.html` | The mind map app. Paste or import Markdown, get a live [markmap](https://markmap.js.org) you can zoom, pan, fold and export. |
| `tools/md2map.py` | Converts a Markdown outline into `.drawio` and `.vsdx` mind maps for whiteboards and diagram tools. |
| `docs/superpowers/specs/` | Design notes for the overview workflow. |

## The app (`index.html`)

Open `index.html` in a browser. There is no build step and no server is required, although serving the folder works too:

```bash
python3 -m http.server 8123
# then open http://localhost:8123
```

The page loads Tailwind, d3 and markmap from public CDNs, so it needs an internet connection the first time it loads.

Features:

- **Live rendering.** The map redraws as you type in the Markdown editor, or on demand with **Generate**.
- **Import.** Use the **Import** button or drag one or more `.md` / `.markdown` / `.txt` files anywhere onto the page. Several files are joined into one map.
- **Two layouts.** *Mind Map* (compact, horizontal) and *Tree* (spacious outline).
- **Navigation.** Scroll to zoom, drag to pan, click a node's circle to fold or unfold it, and **Fit** to bring the whole map back into view.
- **Export.** Download the current map as **SVG** or high-resolution **PNG**.
- **Example and Clear.** Restore the sample note or start from a blank editor.

No notes are uploaded anywhere. The Markdown stays in your browser.

### Markdown it understands

Headings become the trunk and nested bullets become branches:

```markdown
# Project kickoff
## Decisions
- Ship the beta in March
- Weekly check-ins on Tuesdays
## Action items
- Alex: draft the launch plan
  - Include the pricing options
```

## Whiteboard export (`tools/md2map.py`)

`md2map.py` reads the same Markdown outline and lays it out as a tidy left-to-right tree, with each top-level branch in its own colour. It writes two files:

- **`.drawio`**: opens in draw.io / diagrams.net and imports into Lucidchart.
- **`.vsdx`**: a Visio file you can drag straight onto a Zoom Whiteboard, which converts it into editable shapes, connectors and text.

It uses only the Python 3 standard library.

```bash
python3 tools/md2map.py notes.md              # writes notes.drawio and notes.vsdx
python3 tools/md2map.py notes.md -o out/map   # writes out/map.drawio and out/map.vsdx
```

Formatting such as bold, italics and inline code is stripped from node labels. The file needs a single `#` heading as the root, and bullets should use `-` with two spaces of indent per level.

## Granola overview workflow (Claude Code)

The repo is also set up for a [Claude Code](https://claude.com/claude-code) skill, `granola-overview`, that builds one "everything going on" map across many meetings instead of one map per meeting. With the Granola MCP connector enabled, the skill:

1. Lists your Granola folders and recent meetings and asks which to include on each run.
2. Pulls the selected notes.
3. Synthesises them **by theme rather than by meeting**, with context, decisions and open actions under each theme, and a source meeting and date cited on each leaf.
4. Saves the result to `overviews/YYYY-MM-DD-<scope>.md` (never overwriting an earlier run) and copies it to `overview.md` as the latest version.
5. Loads the map into the app and runs `tools/md2map.py` to produce `.drawio` and `.vsdx` files beside the Markdown.

The skill lives in `.claude/skills/granola-overview/` on the machine that runs it and is not committed.

### Privacy

Generated overviews contain meeting content, so `overview.md`, `overviews/` and `.claude/` are listed in `.gitignore`. Keep it that way: meeting notes and their exports should never be committed, pushed or published. The app and tools in this repo contain no meeting or account data.

## License

[MIT](LICENSE) © 2026 Gary Twose
