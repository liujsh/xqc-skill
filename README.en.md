<div align="center">

# ⚡ xqc-skill

**Command Claude Code (CC) & Coding Agents Like a 4am Non-Technical Streamer Boss**

[简体中文](./README.md) · **English**

[![Agent Skills](https://img.shields.io/badge/Agent_Skills-Claude_Code_%7C_Codex_%7C_Antigravity_%7C_Cursor-f59e0b?style=flat-square)](https://agentskills.io/)
[![Status](https://img.shields.io/badge/Purpose-Meme_First_%2B_Cracked_Output-ef4444?style=flat-square)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-10b981?style=flat-square)](./LICENSE)

<br />

<img src="./assets/xqc-token-quote.jpg" alt="Genius is 1% inspiration and 99% tokens — xQc" width="540" />

<br />

> *“You need to execute the code. That's your job. **MY JOB IS TO WRITE SLOP PROMPTS.** Do your job, I'll do mine.”*

</div>

---

> [!CAUTION]
> **⚠️ Disclaimer · Read Before Evaporating Your Tokens**
>
> 1. **Built for Memes First**: This skill recreates the chaotic comedy of xQc yelling at AI coding swarms at 4am with zero coding background. Whether threatening to fire an LLM actually improves code quality is pure cyber-folklore—treat it as entertainment first, productivity hack second.
> 2. **Your API Bill Is Still Real**: *"I don't care about the budget, evaporate tokens"* is fun in a prompt until the invoice hits. You are responsible for all extra token consumption and multi-agent usage 💸.
> 3. **Commit Before You Swarm**: Even though an anti-nuke safety valve forces plain-text confirmation before destructive ops (`git reset --hard`, `rm -rf`), always keep clean Git commits before unleashing mass swarms.

---

## 🔥 How One-Word Spells Work (Yes, Just Type `/xqc swarm it`!)

You don't need to write polite 3-paragraph specs explaining how to coordinate subagents. You cast a short command word and the agent executes the protocol immediately:

### 1. Already discussing a feature or bug? Just drop the spell:
```text
/xqc swarm it
```
*(Once `/xqc` is active in your session, bare spells like `swarm it`, `giga cook`, `scold them`, or `fire yourself` work directly!)*

### 2. Fresh chat? Chain your messy "slop prompt" + spell in one line:
```text
/xqc redo this dashboard right now, it looks like zero-aura plastic slop—swarm it and giga cook!
```

### 3. Need a rant to paste into another CC window? Use the `xQcify` Rewriter:
```text
/xqc prompt check why src/auth/login.ts throws random HTTP 500s, don't break existing API contracts, add unit tests
```

<div align="center">
  <img src="./assets/hero-sweatshop.jpg" alt="4am Streamer Boss Pressuring CC Agent Swarm" width="800" />
</div>

---

## 📖 Boss Shorthand Spellbook

| What You Shout | What Actually Runs |
| :--- | :--- |
| **`/xqc swarm it`** *(or `swarm`)* | **Mass Parallel Interns**: Splits current work into strict non-overlapping file lanes across parallel subagents; main agent works critical path, merges, and verifies. |
| **`swarm harder`** / **`repopulate`** | **Crank & Unblock**: Fires stalled subagents, splits finer, throws a fresh "second-set-of-eyes" agent at stubborn bugs. |
| **`swarm less`** / **`save the ocean`** | **Throttle Down**: Kills duplicate concurrency and finishes single-threaded when machine or budget chokes. |
| **`cook`** *(or any messy slop prompt)* | **Zero-Quiz Build**: Infers stack from repo, asks 0 trivia questions, ships end-to-end. |
| **`mega cook`** / **`giga cook`** | **Adversarial Ship**: Zero `TODO`s or dead buttons + actively tests nasty break-it edge cases before reporting back. |
| **`overcooked`** / **`forget that`** | **Surgical Walk-Back**: Cancels *only* the sub-idea you just walked back while keeping the main build intact. |
| **`zero aura`** / **`line them up`** | **Good-Cop / Bad-Cop Review**: Shows numbered variants side-by-side; freezes winners, **redoes (never nudges)** garbage, and permanently bans hated UI tropes session-wide. |
| **`scold them`** / **`prove it`** | **Read-Only Interrogation**: Hands off edits—audits real execution paths to expose fake fixes with `file:line` proof. |
| **`fire yourself`** | **Smooth Handoff Brief**: Emits a brutally honest copy-paste handoff block for a new chat or model switch (`Astra'd` / `Astrid`). |
| **`narrate`** *(dump 10 raw complaints)* | **Silent Ticket Triage**: Logs numbered tickets without interrupting, collapses shared root causes, fixes in parallel, reports by `#`. |
| **`above my paygrade`** | **Plain-English Call**: Compares ≤2 options with zero jargon and recommends the winner. |

<div align="center">
  <img src="./assets/polite-vs-xqc.jpg" alt="Polite Prompt vs xQc Pressure Mode" width="420" />
  &nbsp;&nbsp;
  <img src="./assets/boss-spells.jpg" alt="xQc Boss Spells Poster" width="420" />
</div>

---

## 🚀 Quick Install

```bash
npx skills add liujsh/xqc-skill -g
```

Or clone directly:
```bash
git clone https://github.com/liujsh/xqc-skill.git ~/.agents/skills/xqc
ln -s ~/.agents/skills/xqc ~/.claude/skills/xqc
```

---

## 🎚️ Intensity Dials

- **`/xqc normal`** *(default)* — 4am floor foreman herding subagent interns + punchy human-impact proof.
- **`/xqc max`** — Full 4am Twitch mic energy (`dud`, firing slacking interns live, `[Chat: ACTUAL CINEMA PogU Aura +10000]`).
- **`/xqc chill`** — 100% of the spellbook mechanics with zero streamer slang.
- Say **`stop xqc`** anytime to return to normal assistant mode.

## 📄 License

[MIT](./LICENSE)
