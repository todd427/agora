# Agora — Multi-Persona Debate Engine

A browser-based multi-persona debate engine. Pose a question, select historical figures from the persona library, and watch them debate each other in character — round by round.

Runs entirely on-device via [WebLLM](https://github.com/mlc-ai/web-llm) and WebGPU. No server, no account, no data leaving the browser.

**Live:** [agora.irish](https://agora.irish)

## Features

- 21 historical personas across 6 collections
- Three debate modes: Open, Formal, Hot Seat
- Multi-voice speech synthesis with per-persona voice assignment
- Tab audio recording with named export and in-app playback
- Five themes: Parchment, Ivory, Slate, Obsidian, Midnight
- Saved setups (localStorage)
- Reply length control

## The Delphic Oracle

A second page at `/oracle/` ([agora.irish/oracle](https://agora.irish/oracle/)) plays the improv game of the same name: a chorus of two to seven personas answers a question as one voice, each adding a single word in turn. One generation per word; each voice sees only the question and the sentence so far.

It is its own single file, `oracle/index.html`, on the same stack and the same origin, so a model already downloaded for the debates loads from cache. It carries its own copy of the persona roster with one-line character notes.

## Requirements

WebGPU-capable browser: Chrome 113+, Edge 113+, Safari 18+.

## Deployment

No build step. Deploy `index.html` and the `oracle/` directory to any static host.

Cloudflare Pages: connect repo, set build command to *none*, output directory to `/` (or repo root).

## Stack

- [WebLLM](https://github.com/mlc-ai/web-llm) (`@mlc-ai/web-llm@0.2.79`) via esm.run CDN
- Web Speech API (TTS)
- MediaRecorder + getDisplayMedia (recording)
- localStorage (themes, persona selection, saved setups)
- Zero dependencies, zero build tooling

## Credits

FoxxeLabs Limited · Letterkenny, Co. Donegal, Ireland · [foxxelabs.ie](https://foxxelabs.ie)
