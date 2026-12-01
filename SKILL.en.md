---
name: grok_x_search
description: "Look up public X (Twitter) posts, reactions and threads through the x_search tool of the locally installed Grok Build CLI, for questions about what people are saying on X."
---

> **Attribution:** This is an unofficial community translation of a skill by the original author **kgmkm**, from the original repository <https://github.com/kgmkm/muse-grok-x-search>, under the MIT License. This translation is not affiliated with the author and is not endorsed by them. It was written from the original `SKILL.md` (71 lines) keeping every command, value and message exactly as specified.

# X Search through Grok Build

## When this skill applies

- Reach for this skill when the user asks for live discussion, reactions or claims taken from X itself, for instance reactions to a product, a post, an announcement or an event.

- For ordinary web pages, use the built-in web search instead, and for Instagram, Facebook and Threads use the social search.

## Setup facts

- The Grok Build CLI lands at `~/.grok/bin/grok`, so put `export PATH="$HOME/.grok/bin:$PATH"` in front of commands run through the shell.

- When the CLI is absent, install it with the official installer from x.ai, after reading the script once to confirm it only writes inside the user's home directory.

- Before searching, check the sign-in state with `grok models`.

  - While signed in, the run prints "You are logged in with grok.com" together with the available models.
  - While signed out, the run prints "You are not authenticated", and any search attempt fails with "Not signed in".

## Signing in

- Kick off sign-in with `grok login --device-code` in the background while the user is present and ready, since the code expires.

- Hand the user the URL and the code from the output and let them sign in with their own X account on their own device.

- Never ask for, receive or type the user's X password or one-time codes, and never read or print `~/.grok/auth.json`.

- Hold off searching until the login process reports success.

## When a session has expired

- A sign-in does not last forever. Sessions expire, and in the author's own environment re-authentication has repeatedly been needed (for example on 2026-11-03, 2026-11-12 and 2026-11-17). Treat expiry as routine, not as a setup failure.

- Spot it before every search with `grok models`: when it prints "You are not authenticated" rather than "You are logged in with grok.com", the session has expired. A search tried in this state fails with "Not signed in".

- Recover through the same device-code flow as the first sign-in: launch `grok login --device-code` in the background only while the user is present, give them the URL and code, wait for success, then check again with `grok models` and run the search again.

## Running a search

- Run a single tightly scoped search per question with the headless pattern below, which completed a real search in about 26 seconds in testing on 2026-11-01.

  - `grok --no-subagents --max-turns 6 --reasoning-effort low -p "<prompt>"`

- Shape the prompt so it covers every item below.

  - Tell the agent to use X Search (x_search), and to skip web search when the user wants X only.
  - Give the exact topic, names or hashtags, plus a date range when recency matters to the user.
  - Rule out every write action in explicit words, covering posting, replying, liking, reposting and following, and state that the task is read-only.
  - Ask for a bounded number of representative posts, each with its date, account, a short summary and the direct x.com URL.
  - Ask for an honest "not found" answer rather than invented posts.
  - Ask for the answer in the user's language.

- Store the full output in a file in the workspace when the result may be worth coming back to.

## Working style

- Whenever related operations can be batched, pack them into as few calls as possible, so the user approves once instead of many times.

## Cost and limits

- Searches draw on the user's Grok subscription pool, so keep calls infrequent, tightly scoped and low-effort rather than broad and repeated.

- Stick with the default model unless the user asks for a specific one, because cheaper fast models are untested for x_search quality.

- Treat the returned posts as other people's claims, attribute them to their accounts, and quote only short fragments.

## Fallbacks

- When the CLI is signed out and the user cannot re-authenticate, fall back to another x_search route the user already has, such as Hermes Agent with xAI credentials.

- The paid `XAI_API_KEY` route also exists, but present it as an option and verify it in the user's environment before relying on it.
