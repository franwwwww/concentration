# concentration

**A Claude skill for focus: one goal, only the context that matters, the smallest complete change, proof before claims, short answers.**

[![Stars](https://img.shields.io/github/stars/franwwwww/concentration?style=flat)](https://github.com/franwwwww/concentration/stargazers) [![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE) [![Agent Skill](https://img.shields.io/badge/agent-skill-8A2BE2)](https://agentskills.io)

[Install](#install) · [How it works](#how-it-works) · [Where it comes from](#where-it-comes-from) · [Italiano](#italiano)

The most-starred Claude skills include several that improve how the agent works: one cuts code, one cuts words, one forces verification, one manages context. Installed together they overlap, contradict each other and fill the context they are meant to save. concentration puts their shared ideas in one short file.

## Install

**Any agent, one command** (Claude Code, Codex, Cursor and the others supported by [skills](https://github.com/vercel-labs/skills); needs Node.js):

```bash
npx skills add franwwwww/concentration -g
```

**Claude Code, as a plugin:**

```text
/plugin marketplace add franwwwww/concentration
/plugin install concentration@concentration
```

**Claude app (web, desktop, mobile):** download [concentration.zip](https://github.com/franwwwww/concentration/raw/main/dist/concentration.zip) and upload it in the Skills section of your Claude settings. Menu names can change between versions.

**By hand:**

```bash
git clone --depth 1 https://github.com/franwwwww/concentration.git
mkdir -p ~/.claude/skills && cp -R concentration/skills/concentration ~/.claude/skills/
```

**Or ask your agent:** `Install the concentration skill globally from https://github.com/franwwwww/concentration`

Type `/concentration` to start it. As a plugin the command may appear as `/concentration:concentration`.

## Use

```text
/concentration                 full mode, for normal work
/concentration lite            questions and small edits
/concentration max             long, risky or already failing work
/concentration off
```

It works for code, research, writing and analysis, and stays on for the session.

## How it works

| Step | What Claude does |
|---|---|
| 1. Lock the target | Fixes the goal, a "done" test that can fail, and what is out of scope |
| 2. Load only what matters | Searches before reading, reads sections instead of folders, filters logs |
| 3. Smallest complete change | Reuses what exists, and still follows the change to every place it touches |
| 4. One thing at a time | Parks new ideas in a "later" list |
| 5. Find the cause | One hypothesis, one change. After three failed fixes it questions the assumption |
| 6. Prove it | Says "works" only after running the check, or writes "not checked" |
| 7. Report briefly | Outcome first, then what you need to decide or use it |

For long sessions it repeats the goal after each stage, suggests when to compact, and in `max` keeps a [state file](skills/concentration/assets/state-template.md) you can resume from.

**What it never cuts:** input validation, security, accessibility, protection against data loss, warnings, and anything you asked for.

### The difference in one reply

> **Without:** Great question! I've gone ahead and made several improvements to your date parser. Among other things, I refactored the helper module and it should now work correctly.
>
> **With:** The parser now accepts `DD/MM/YYYY`. All 14 tests pass, including the one that failed. Not checked: two-digit years.

(An invented example, to show the format.)

## Where it comes from

The starting point is the 50 most-starred Claude skill repositories as ranked on 28 December 2026. Thirteen of them are about how the agent performs, and the relevant skills in eight of those were read for this one. The full list, the choices and the exclusions are in [docs/top-50.md](docs/top-50.md).

| Source | Idea kept |
|---|---|
| [obra/superpowers](https://github.com/obra/superpowers) | Evidence before claims, root cause before fixes, stop after three failures |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Facts are the agent's job and decisions are the user's; fast feedback loops; handoffs |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | Compact at task boundaries, use the native context meter |
| [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) | Stated assumptions, surgical changes, verifiable goals |
| [ponytail](https://github.com/DietrichGebert/ponytail) | The ladder from "does it need to exist" to "write it" |
| [caveman](https://github.com/JuliusBrussee/caveman) | Answer first, cut ceremony, never lose a "not" |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | Context as a budget, primary sources, a fresh reviewer who tries to disprove |
| [i-have-adhd](https://github.com/ayghri/i-have-adhd) | Repeat the state, park the tangents, one next step |

The text is original. Nothing was copied from these projects, and their authors have not endorsed this one.

## Limits

- There is no benchmark yet. Tokens saved and tasks completed have not been measured, so this page gives no percentages. If you measure it, open an issue with the method.
- It changes how Claude works, not what the model knows.
- If you already use superpowers or ponytail, turn off the overlapping one. Two sets of rules for the same thing cost context and can conflict.
- Your instructions and your project's `CLAUDE.md` come first.

## Italiano

**Una skill per Claude che lo tiene sul punto: un obiettivo, solo il contesto che serve, la modifica più piccola ma completa, prove prima delle affermazioni, risposte brevi.**

Installazione: `npx skills add franwwwww/concentration -g`, oppure scarica [concentration.zip](https://github.com/franwwwww/concentration/raw/main/dist/concentration.zip) e caricalo nella sezione Skill delle impostazioni di Claude.

Uso: `/concentration` per il lavoro normale, `lite` per domande e piccole modifiche, `max` per lavori lunghi o che stanno fallendo, `off` per spegnerla. Funziona per codice, ricerca, scrittura e analisi, e risponde nella tua lingua.

Nasce dallo studio delle 50 repository di skill per Claude con più stelle al 28 dicembre 2026. L'elenco e i criteri sono in [docs/top-50.md](docs/top-50.md).

## License

[MIT](LICENSE)

## Contribute

Open an [issue](https://github.com/franwwwww/concentration/issues) with a real example: what you gave the skill, what came back, what you expected. Take personal data out first. If the skill is useful to you, a star helps other people find it.
