# See-AI + Package-AI

**Created by aaayafuj.** See-AI is Agent-Code on your phone: Jack's own models
only, packaged by Package-AI, answering offline on the device. No other
models, no outside API. The auto-router picks the right own model for each
message — you never switch.

## Latest versions

| App | Version | File |
|---|---|---|
| See-AI | **v1.6.0** (versionCode 15) | `See-AI.apk` |
| Package-AI | **v1.5.0** (versionCode 6) | `Package-AI.apk` |
| Update feed | 2026-12-18 | `update.json` |

## Install order

1. Install **Package-AI.apk** first (once) — it stores the encrypted brain
   (`brain.pkg`) in your storage.
2. Install **See-AI.apk** — it finds Package-AI by itself and lists the models.
3. Updates preserve your chat history; only you can delete it.

## Models (17)

| Model | Role | Items | Status |
|---|---|---|---|
| Conversation model | Normal chat, everyday English | 108 | installed |
| Code model (Pida-Me) | Python code, programming help | 76 | installed |
| V-Me | Nmap security auditing, OZAR-OS, Python systems — large-token brain | 696 | installed |
| Lar-X | Advanced agent — business, automation, multi-step, delegation (12,800 trained, 1,000 indexed) | 1000 | installed |
| Math model | Arithmetic to university math, reasoning shown — 336 InfoBooks topics | 304 | installed |
| Skills / Agent model | Understand-Plan-Execute-Verify, agent help, projects | 697 | installed |
| Knowledge model | Books, docs, facts from Jack sources | 174 | installed |
| ALLM-Worder | Words & language, Skills chain | 697 | installed |
| Archie (Jaz-X) | Planner / software architect | 1 | installed |
| Dex (Jaz-X) | Debugger | 1 | installed |
| Rhea (Jaz-X) | Code reviewer | 1 | installed |
| Sentinel (Jaz-X) | Security auditor | 1 | installed |
| Mira (Jaz-X) | Mentor / researcher, teach & explain | 1 | installed |
| Lumen (Jaz-X) | Creative director, image/video prompts | 1 | installed |
| Juno (Jaz-X) | Voice assistant, short talk | 1 | installed |
| allm2.1 — Sigma-X model | Jack language Sigma-X | 0 | awaiting-file |
| Osta model | Jack trained model | 0 | awaiting-file |

Agent complexity scale (Jack): Simple 100–500 · Basic business 500–2,000 ·
Intermediate 2,000–10,000 · **Advanced 10,000–50,000+ — Lar-X is Advanced
(entry) with 12,800 training examples.**

## Features

- Advanced agent (Lar-X): business support/sales/ops, automation, multi-step
  planning, subagent delegation, error recovery, verification with proof
- Natural voice call: never stops listening, continues where you left,
  every word understood; natural voice auto-picked, voice picker with preview
- Sidebar chats: New chat, search, history Today/Yesterday/Older with small
  named topic titles, tap to continue old chats
- Follow-up memory: "ok" / "yes" / "and" continue the same topic/list
- 1,295 natural opener examples — "Here is…" / "Let's…" / Yes only when it fits
- Designed Markdown answers, colored code, folded Reasoning & Proof
- Math with reasoning, V-Me Nmap/OZAR-OS/Python systems
- Offline brains; internet only for updates and sending ideas to the See-AI Team
- Ideas: send feature ideas + any file to the See-AI Team from inside the app

## How auto-update works

See-AI reads `update.json` from this repository
(`https://raw.githubusercontent.com/sonlucifer333-svg/see-ai/main/update.json`),
compares versions, downloads `See-AI.apk` / `Package-AI.apk`, verifies the
SHA-256 hashes in the JSON, and installs. Every new version is uploaded here
with an updated `update.json` and this README — phones gather it themselves.

## Changelog (latest first)

- **v1.6.0 / Package-AI v1.5.0 (2026-12-18)** — Lar-X advanced agent model:
  12,800 training examples (~3.48M tokens), 1,000 indexed on phone,
  auto-router for agent/business/automation tasks. README added to every update.
- **v1.5.0 / Package-AI v1.4.0 (2026-12-18)** — V-Me model: Nmap + OZAR-OS +
  Python systems, 696 pairs, ~747k tokens.
- **v1.4.4 (2026-12-18)** — Update feed points at this GitHub repo; self-update live.
- **v1.4.3 / Package-AI v1.3.0 (2026-12-18)** — 1,295 natural openers, small
  named history topic titles.
- **v1.4.2 (2026-12-18)** — Sidebar chats/history; "and" continues the same list.
- **v1.4.1 (2026-12-18)** — Natural voice, never-stop-listening call,
  continue-from-where-you-left.
- **v1.4.0 / Package-AI v1.2.0 (2026-12-18)** — Math model (304 pairs,
  336 InfoBooks topics).
- **v1.3.x (2026-12-18)** — Serious-AI expansion, premium icon, identity/math
  reasoning, follow-up memory.
- **v1.2.x (2026-12-18)** — Package-AI encrypted brain, own-models-only,
  auto-router, voice call, designed Markdown + colored code.
- **v1.0.0–v1.1.0 (2026-12-18)** — First See-AI: chat modes, Brain/Skills/Ideas,
  advanced icon-dock UI.

## Honest limits

- Answers are packaged-brain retrieval + compositional solvers + persona
  styles, not allm2.1/Osta neural weights running on the phone (those slots
  await Jack's model files). Lar-X/V-Me training files are fine-tune-ready.
- Voice quality and recognition depend on the phone's voice engine;
  recognition may need internet on some phones. Brains are offline.
- Brain encryption is casual-open/copy protection; the key seed is in the apps.
- APKs are debug-signed with persistent keystores (updates install over old
  versions, history preserved); Android may ask to allow installs.

*See-AI + Package-AI — created by aaayafuj. Create. Learn. Build. Improve.*
