# X Search via Grok — muse-grok-x-search (Arabic + English)

An Arabic and English translation of the skill **muse-grok-x-search**, which adds searching X (formerly Twitter) posts and reactions to Muse.

> **Attribution:** The original skill is by **kgmkm**, from the repository <https://github.com/kgmkm/muse-grok-x-search>, under the MIT License (519 stars as of 1 December 2026). This is an unofficial community translation, not affiliated with the author and not endorsed by them.
>
> **Note:** This is a third-party skill. Review its files and the X and xAI terms of service before installing, and install it only if you are comfortable with its source. Never hand your password or codes to anyone; sign-in happens with your own account on your own device.

## What the skill does

Muse's built-in search covers Instagram, Facebook and Threads, but not X. This skill calls the **Grok Build** CLI (xAI's coding agent) from inside Muse and uses its built-in `x_search` tool to search public posts on X.

Clarification: Grok is xAI's product, not X's — the skill only uses it as a tool to search public posts on X.

Examples of what to ask once it is installed:

- "What are the reactions on X to this announcement?"
- "Collect the quotes and replies to the post I published last week"
- "How was this news received on X?"

The skill is **read-only by design**: the prompt sent to Grok explicitly forbids posting, replying, liking, reposting and following. It is for research only, not for managing your account.

## Why it helps an Arabic-speaking user

- X is the main arena for live Arabic discussion: breaking news and reactions to products and announcements appear there first, often in Arabic.
- The skill asks for the answer in the user's language, so results arrive in Arabic, each with its date, account, short summary and direct link.
- Instead of scrolling through hundreds of posts by hand, you get a bounded set of representative posts, and an honest "not found" answer instead of invented results.

## Installation steps (verified)

Requirements:

- Muse in an environment with shell access.
- The [Grok Build](https://x.ai) CLI, installed with the official installer from x.ai (after reading the install script once to confirm it only writes inside your home directory).
- An account able to use Grok Build: a SuperGrok subscription or an X Premium family plan, or a paid `XAI_API_KEY` as an alternative.

Manual install (Arabic or English — pick one):

```bash
mkdir -p ~/workspace/custom-skills/grok_x_search
cp SKILL.ar.md ~/workspace/custom-skills/grok_x_search/SKILL.md
```

For the English version, replace the last line with:

```bash
cp SKILL.en.md ~/workspace/custom-skills/grok_x_search/SKILL.md
```

You may also copy `skill.yaml` from the original repository into the same folder if you want the original skill metadata.

On first use, sign in once: Muse starts a device-code sign-in (`grok login --device-code`); open the URL it shows on your own device and approve it with your own X account. Credentials stay inside your own environment only, and are never read or printed.

Check the sign-in state before every search:

```bash
export PATH="$HOME/.grok/bin:$PATH"
grok models
```

If it prints "You are not authenticated", the session has expired (a routine, recurring event); sign in again with the same device-code flow, then retry the search.

## Test result (1 December 2026)

**Partial — installation and structure verified; a live query needs the user's own xAI API key.**

What was verified:

- The translated files were copied to an isolated test folder `~/workspace/muse-skills-test/install-test/muse-grok-x-search/`, and a purpose-written check script verified both files' structure and frontmatter (name `grok_x_search` and description) and every exact command and value: `export PATH="$HOME/.grok/bin:$PATH"`, `grok models`, `grok login --device-code`, the headless pattern `grok --no-subagents --max-turns 6 --reasoning-effort low -p "<prompt>"`, the messages "You are logged in with grok.com", "You are not authenticated" and "Not signed in", and the dates 2026-11-01, 2026-11-03, 2026-11-12 and 2026-11-17 — result: pass.
- The documented invocation path was tried without credentials: `grok models`, after adding `~/.grok/bin` to PATH, returned `grok: command not found` (exit code 127), and no `~/.grok/bin` directory exists — the Grok Build CLI is simply not installed in the test environment. This is a clean, expected failure, not a fault in the skill.
- Credentials required: the primary route is a device-code sign-in with the user's own X account plus a Grok subscription (SuperGrok or X Premium); the paid fallback is an `XAI_API_KEY`. The translator holds neither, so no live query was run.

What was not tested: a live query on X, which needs the user's own X account and Grok subscription.

## Files

| File | Contents |
| --- | --- |
| `SKILL.ar.md` | The full Arabic translation of the skill |
| `SKILL.en.md` | An English wording written by the translator, with the same instructions, commands and values |
| `README.md` | The Arabic version of this file |
| `README_EN.md` | This file (English) |
| `LICENSE` | The MIT License with the original author's copyright line (kgmkm) |
| `VIDEO_BRIEF.md` | A ready brief for a short introductory video |

The original source for comparison and review: <https://github.com/kgmkm/muse-grok-x-search> — including `docs/terms-research.md` (the author's terms review and publication decision of 2026-11-02) and `docs/findings.md` (notes on testing SearXNG and RustXNG).

## Video: how to download the skill

A tutorial video showing how to download and install the skill step by step is coming — its link will be added here when published.

## License

MIT — see the `LICENSE` file. Original copyright: Copyright (c) 2026 kgmkm.
