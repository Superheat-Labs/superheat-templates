[English](./README.md) | [简体中文](./README.zh-CN.md)

# Superheat™ Templates

Brand-standard templates, a design system, and AI-agent skills for building **Superheat pitch decks, sales decks, and white papers**, so anyone on the team can produce an on-brand document without starting from a blank page (repository `Superheat-Labs/superheat-templates`).

Nothing here is hosted or deployed. Each template is one self-contained HTML file: copy it, fill it, open it in Chrome, and print to PDF. Do it by hand, or ask **Claude Code** or **Codex** to build it (see [Using with AI agents](#using-with-ai-agents)).

> The heater is the commodity. The **presentation** shouldn't be. Every Superheat deck and paper should look like it came from the same house: same orange, same Geist headlines, same DM Mono numbers, same pixel voice.

## Development Workflow

One branch: `main`. Branch from `main` and open a PR into `main`. There is no CI, no build step, and no deployment; changes are checked by eye in Chrome (see [Testing a change](./CONTRIBUTING.md#testing-a-change)).

The brand CSS lives in two places on purpose: canonical in `design-system/superheat-*.css`, inlined in `templates/*/template.html`. Any CSS change goes into both in the same commit. Full rules: [CONTRIBUTING.md](./CONTRIBUTING.md).

## Tech Stack

- Plain HTML and CSS, no dependencies and no build step
- A small vanilla-JS script in the deck template (slide navigation, theme sync, counter, progress bar)
- Google Fonts: Geist, DM Mono, Press Start 2P
- Chrome's print dialog for PDF export
- Claude Code skills (`skills/`) and a tool-agnostic agent playbook (`AGENTS.md`)

## System Design

```mermaid
flowchart LR
  Author["Team member"]
  Agent["Claude Code or Codex"]
  subgraph Repo["superheat-templates"]
    Rules["AGENTS.md, CLAUDE.md<br/>skills/"]
    Tpl["templates/*/template.html"]
  end
  Doc["Filled HTML deck or paper"]
  Chrome["Chrome"]
  Fonts["Google Fonts"]
  PDF["PDF"]
  Workspace["superheat-workspace<br/>reference deck and memo"]

  Author -->|asks| Agent
  Author -->|copies by hand| Tpl
  Agent -->|reads| Rules
  Agent -->|copies and fills| Tpl
  Tpl --> Doc
  Doc -->|opened in| Chrome
  Chrome -->|loads fonts| Fonts
  Chrome -->|print to PDF| PDF
  Rules -.->|style reference| Workspace
```

- An author asks an agent for a deck or paper; the agent follows `AGENTS.md` or the matching skill, copies a template, fills every `[[placeholder]]`, and hands back one HTML file.
- Or the author copies a template and fills it by hand.
- The finished file opens in Chrome, which loads the three fonts from Google Fonts, and prints to a `1280×720` landscape PDF (deck) or a US-Letter portrait PDF (paper).

## Dependencies

```mermaid
flowchart TD
  subgraph Agents["Agent layer"]
    Claude["CLAUDE.md"]
    AgentsMd["AGENTS.md"]
    SkDeck["skills/superheat-pitch-deck"]
    SkPaper["skills/superheat-whitepaper"]
  end
  subgraph Brand["design-system/"]
    Tokens["superheat-tokens.css"]
    DeckCss["superheat-deck.css"]
    PaperCss["superheat-whitepaper.css"]
    Bible["README.md brand bible"]
  end
  Components["components/README.md"]
  DeckTpl["templates/pitch-deck"]
  PaperTpl["templates/whitepaper"]
  Fonts["Google Fonts"]

  Claude --> AgentsMd
  AgentsMd --> SkDeck
  AgentsMd --> SkPaper
  SkDeck --> DeckTpl
  SkPaper --> PaperTpl
  SkDeck --> Bible
  SkPaper --> Bible
  SkDeck --> Components
  SkPaper --> Components
  DeckCss --> Tokens
  PaperCss --> Tokens
  Tokens -.->|inlined into| DeckTpl
  DeckCss -.->|inlined into| DeckTpl
  Tokens -.->|inlined into| PaperTpl
  PaperCss -.->|inlined into| PaperTpl
  Tokens --> Fonts
```

Dashed edges are copies kept in sync by hand, not imports. No other Superheat repo depends on this one; the skills are installed into other projects by copying `skills/` into `.claude/skills/`.

## What You Can Build

| Template                                                   | Output                          | Skill                  |
| ---------------------------------------------------------- | ------------------------------- | ---------------------- |
| [`templates/pitch-deck/`](./templates/pitch-deck/)         | 16:9 slides, landscape PDF      | `superheat-pitch-deck` |
| [`templates/whitepaper/`](./templates/whitepaper/)         | US-Letter pages, portrait PDF   | `superheat-whitepaper` |

## Using with AI agents

Open this repo in **Claude Code** or **Codex** and ask:

> "Build a Superheat pitch deck from this memo." · "Draft a Superheat whitepaper on X."

The agent reads the rules on its own (`CLAUDE.md` / [`AGENTS.md`](./AGENTS.md)), copies the right template, fills it in, and hands you a print-ready HTML file. Nothing to configure.

To use the skills from other projects in Claude Code, install them once (per-project and symlink options in [skills/README.md](./skills/README.md)):

```bash
cp -r superheat-templates/skills/*  ~/.claude/skills/
```

**By hand:** copy [`templates/pitch-deck/template.html`](./templates/pitch-deck/) or [`templates/whitepaper/template.html`](./templates/whitepaper/), replace the `[[placeholders]]`, open in Chrome, print to PDF.

## The Brand in 20 Seconds

- **Color:** one accent, Superheat orange `#FF5500`, on ink/paper. Never a second hue.
- **Type:** **Geist** (headlines and body, weight 400/300), **DM Mono** (all numbers and data), **Press Start 2P** (pixel kickers and tags).
- **Move:** headlines set the point in two colors: setup in ink, payoff in `<span class="a">orange</span>`. Numbers are always mono. One orange moment per slide.
- **Voice:** claims not labels; numbers first; always keep the honest caveat.

Full rules: [design-system/README.md](./design-system/README.md).

## Project Structure

```text
superheat-templates/
├── design-system/               # The brand: color, type, components, voice, canonical CSS
│   ├── README.md                # Brand bible (start here)
│   ├── superheat-tokens.css     # Color, type families, reset
│   ├── superheat-deck.css       # 16:9 deck layout and components
│   └── superheat-whitepaper.css # Letter-page layout and components
├── templates/                   # Copy-and-fill starting points (self-contained HTML)
│   ├── pitch-deck/              # template.html and guide
│   └── whitepaper/              # template.html and guide
├── components/                  # Copy-paste markup for every block
├── skills/                      # Claude Code skills: superheat-pitch-deck, superheat-whitepaper
├── examples/                    # Pointers to the canonical reference deck and whitepaper
├── AGENTS.md                    # Agent playbook (any tool): workflow and brand rules
├── CLAUDE.md                    # Claude Code specifics (defers to AGENTS.md)
└── CONTRIBUTING.md              # How to change a brand rule and keep everything in sync
```

## Documentation

| File                                                                 | Contents                                                             |
| -------------------------------------------------------------------- | -------------------------------------------------------------------- |
| [design-system/README.md](./design-system/README.md)                 | Brand bible: color tokens, typography, document types, rhythm, voice. |
| [components/README.md](./components/README.md)                       | Copy-paste markup for every deck and whitepaper block.               |
| [templates/pitch-deck/README.md](./templates/pitch-deck/README.md)   | Deck quick start, slide catalog, themes, do and don't.               |
| [templates/whitepaper/README.md](./templates/whitepaper/README.md)   | Whitepaper quick start, page and block catalog, do and don't.        |
| [skills/README.md](./skills/README.md)                               | Installing and using the two Claude Code skills.                     |
| [examples/README.md](./examples/README.md)                           | Where the reference deck and memo live and what to study in them.    |
| [AGENTS.md](./AGENTS.md)                                             | Agent workflow, brand rules, block catalog, pre-flight checklist.    |
| [CLAUDE.md](./CLAUDE.md)                                             | Claude Code notes.                                                   |
| [CONTRIBUTING.md](./CONTRIBUTING.md)                                 | Changing the brand, adding components, testing a change.             |

## Requirements

- Chrome (fonts, layout, and print to PDF are checked there).
- Optional: Claude Code or Codex to build documents for you.

## Setup

Clone the repo next to the project you write documents in: the skills look for `superheat-templates` nearby (typically a sibling folder) and ask for its path if they can't find it. There are no packages to install and no environment variables.

## Development

- Edit a brand rule in `design-system/superheat-*.css`, then copy the changed rule verbatim into the matching `templates/*/template.html` `<style>` block.
- Token changes (color, font) also update the token table in `design-system/README.md` and the snippet in `components/README.md`.
- New components: CSS in the design system, inlined into the template with a `[[placeholder]]` scaffold, an entry in `components/README.md`, and a row in the template's README catalog.

## Code Quality Checks

There are no automated checks. Before merging:

- Open the edited template in Chrome: fonts load, layout holds, deck themes switch.
- Print to PDF with **Background graphics ON**: deck is landscape `1280×720`, paper is portrait Letter with correct page breaks.
- Compare against the reference deck and memo for drift.

## Export to PDF

Both templates print from Chrome with zero setup (`Ctrl/Cmd-P` → **Save as PDF**, **Background graphics ON**, **Margins None**):

- **Deck:** Layout **Landscape**, paper `1280×720` if offered. Navigate on screen with ← → and space.
- **White paper:** Layout **Portrait**, paper **Letter (8.5×11)**.

## Common Commands

| Command                                                   | Description                                    |
| --------------------------------------------------------- | ---------------------------------------------- |
| `cp templates/pitch-deck/template.html ../my-deck.html`   | Start a new deck from the template.            |
| `cp templates/whitepaper/template.html ../my-paper.html`  | Start a new whitepaper from the template.      |
| `cp -r skills/* ~/.claude/skills/`                        | Install both skills for Claude Code.           |
| `grep -n '\[\[' my-deck.html`                             | Find placeholders you have not filled yet.     |

## Notes

- Build documents in their own project, not here: `scratch/` and `drafts/` are git-ignored for that reason.
- Don't convert templates to link external CSS, add dependencies, or edit a template's `<script>`; the self-contained single file is the point.
- The reference deck and memo live in the private `superheat-workspace` repo under `market-research/` (see [examples/README.md](./examples/README.md)).
- Changing brand fundamentals (color, the three fonts, the core type moves) needs sign-off and lands everywhere in one commit.
