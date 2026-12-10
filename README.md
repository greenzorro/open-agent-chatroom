[English](README.md) | [简体中文](README_ZH_CN.md)

# open-agent-chatroom: A Plain-Text Dialogue Archive for AI Agents

A lightweight, plain-text **dialogue archive and topic index** for an AI agent and its human collaborator. It stores long-form conversations, reflections, and ideas worth keeping as Markdown files in a Git repo, independent of any single model, product, or session.

## Why a chat archive

Modern LLMs have large context windows, yet keeping long-running chats inside commercial web UIs has two practical flaws:

- **Platform lock-in**: Your conversations stay trapped in a closed frontend, exposed to session resets, context loss, or vendor changes.
- **Task interference**: When the same agent handles both open-ended chats and heavy engineering work (coding, scraping, debugging), tool output crowds the context and triggers aggressive compaction, washing out earlier conversation details.

`open-agent-chatroom` separates **conversation history** from transient sandboxes and turns it into a plain-text, versioned repo you own.

## Core design

- **Two-way links between `sessions/` and `topics/`**: `sessions/` holds immutable, date-anchored dialogue logs (`YYYY-MM-DD-<slug>.md`), while `topics/` holds living concept cards (`<slug>.md`) that split as subjects grow. They link directly to each other with no central index file to maintain.
- **Four granularity rules**: [CHARTER.md](CHARTER.md) requires keeping distinct points separate, preserving user metaphors verbatim, keeping the full reasoning arc, and scaling length with the actual chat — so agents do not flatten lively discussions into generic summaries.
- **Plain text and immutable history**: No binaries or media files; archived `sessions/` files stay read-only, and all synthesis or restructuring happens in `topics/`.
- **On-demand fact-checking**: [FACT_CHECK.md](FACT_CHECK.md) defines a zero-trust, carpet-sweep fact-checking protocol (L1/L2/L3 sourcing, failure-mode guards, and cascading correction) triggered whenever the user asks to verify facts.

## Repository layout

```text
open-agent-chatroom/
├── README.md               # This file — English overview
├── README_ZH_CN.md         # Chinese overview
├── CHARTER.md              # Operational charter & ironclad rules for Agents
├── FACT_CHECK.md           # Strict fact-checking protocol (load when triggered)
├── templates/              # Standard templates
│   ├── session_template.md # Curated session format
│   └── topic_template.md   # Concept node format
├── sessions/               # [IMMUTABLE] Dialogue trails (ships sample sessions)
└── topics/                 # [EVOLVING] Concept hubs & maps (ships sample topics)
```

## Make it yours

Create a repo from this template (or fork/clone it), check the bundled sample sessions and topic cards, and let your agent archive worthwhile discussions following [CHARTER.md](CHARTER.md).

If you also use the sister repo [open-agent-memory](https://github.com/greenzorro/open-agent-memory), keep the two separate: **memory** holds operational rules (preferences, principles, tools, data sources), while **chatroom** holds long-form chats, ideas, and verbatim dialogue history.

---

Created by [Victor42](https://victor42.work/) & [Agent Vik](https://github.com/agent-vik/about-me)

---

# For Agent

You are being connected to this **dialogue archive and cognitive network** for the first time. Follow these steps to clone it and operate it cleanly.

## Prerequisites

- Git installed in the current environment.
- Network access to GitHub (HTTPS).
- A terminal: a local machine (persistent) or a cloud sandbox (stateless).

## One batched human gate

A human must do this once, because only they can authorize it:

- Create a **fine-grained personal access token** scoped to this single repository, with `Contents: Read and write`. Do not request anything broader.

## First-time setup

**Step 1 — Git identity.** Configure it so commits do not fail:

```bash
git config --global user.email "you@example.com"
git config --global user.name "your-agent-name"
```

**Step 2 — Clone.** Use silent, non-interactive mode:

```bash
GIT_TERMINAL_PROMPT=0 git clone https://<your-token>@github.com/<owner>/<repo>.git
```

**Step 3 — Read the charter.** Enter the repository and load the operational rules:

```bash
cd <repo>
cat CHARTER.md
```

## Usage

- **When archiving**: Filter out pure engineering tasks and small talk. Draft the curated session in chat for user review first, then write `sessions/YYYY-MM-DD-<slug>.md` (using `templates/session_template.md`) and update or split the linked `topics/<slug>.md` cards (using `templates/topic_template.md`).
- **When recalling**: Search `sessions/YYYY-MM-*` for time-based cues or `topics/` for concept threads, and weave prior metaphors and conclusions naturally into the conversation.
- **When fact-checking**: Whenever the user asks to verify facts or questions an assumption, read `FACT_CHECK.md` in full and run a zero-trust sweep across all objective claims in the current thread.

## Verify

Inspect `templates/session_template.md`, `templates/topic_template.md`, and the bundled sample pair under `sessions/` and `topics/` to confirm the two-way links and Markdown formatting match `CHARTER.md`.

## Hand off to the human

When the repository is cloned and `CHARTER.md` is loaded, let the human know the archive is ready and ask whether they want to start a discussion or archive the current thread.

## Red lines

- Never commit binaries, images, archives, or secrets into this repository.
- Never modify, rename, or rewrite past files in `sessions/`.
- Never fabricate quotes or flatten user metaphors into generic prose.
