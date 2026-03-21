# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Agora is a single-page, browser-based multi-persona debate engine that runs entirely on-device via WebLLM and WebGPU. Historical figures debate topics in character, with text-to-speech, recording, and transcript export. Live at agora.irish.

## Single-File Architecture

The entire application is one file: `index.html` (~1550 lines, ~92KB). There is no build step, no bundler, no package manager, no server, and no external dependencies beyond CDN imports. All CSS, HTML, and JavaScript are inline.

**To run:** Open `index.html` in a WebGPU-capable browser (Chrome 113+, Edge 113+, Safari 18+).

**To deploy:** Copy `index.html` to any static host. For Cloudflare Pages: build command = none, output directory = `/`.

There is no test suite or linter configured.

## Key Architecture

**Progressive Disclosure UI:** The main view (`#view-setup`) uses three progressive steps controlled by `updateAppState(state)` and body classes (`state-loading`, `state-setup`, `state-debating`):
1. `#step-model` — always visible (model selector/loader)
2. `#step-setup` — revealed after model loads, collapses into a summary bar during debate
3. `#step-debate` — revealed when debate starts, with sticky controls bar

The setup sections use CSS `grid-template-rows: 0fr/1fr` transitions for smooth collapse/expand. The transcript view (`#view-transcript`) remains a separate view toggled via `showView()`.

**Debate Engine Loop:** `beginDebate()` → `runNextTurn()` → `runPersonaTurn()` → WebLLM streaming → UI update → repeat. Three modes: Open (round-robin), Formal (fixed rounds + closings), Hot Seat (one persona interrogated).

**LLM Integration:** Each of the 21 personas has a system prompt defining their character. `DEBATE_PREAMBLE` provides common debate instructions. Context compression kicks in after 12 turns — early turns are summarized to stay within token limits. Generation params: temp=0.85, top_p=0.92.

**State Management:** All state is in global JS variables (no framework, no event system). Persistence uses localStorage keys: `agora_theme`, `agora_personas`, `agora_setups`.

**Voice/TTS:** Web Speech API with heuristic voice matching via VOICE_HINTS (gender + language). Auto-speak option plays each turn aloud.

**Recording:** Tab audio capture via `getDisplayMedia` (Chrome 113+), saved as WebM.

## External Dependencies (CDN)

- `@mlc-ai/web-llm@0.2.79` via esm.run
- Google Fonts: Cinzel, Crimson Pro, JetBrains Mono
