# Ways to get notified when an AI coding agent is done

**Hook:** Every coding agent can now run long enough that watching the terminal is a waste of time. The real question is how you want to be told, and whether you also need to answer.

**Problem:** "Notify me when it's done" mixes two jobs. One is a completion ping: the run ended, come back when you can. The other is a decision: the agent is blocked on a permission, a deploy, or a choice, and waiting costs time. Claude Code, Cursor, and Codex each have built-in or hook-based ways to do the first job. They do not all do the second job in the same way. A lot of blog posts collapse those into one product pitch.

**Solution:** Use the table below to pick a path, then read the short setup for each. Official and built-in options come first. Hooks plus ntfy, Pushover, or Slack come next. An MCP phone or text server, such as AGline, is one option when you need a reply, not only a ping. No numbers in this guide are benchmarks. They are setup facts and trade-offs.

## Quick comparison

| Approach | Reaches your phone? | Can carry your answer back? | Best when |
| --- | --- | --- | --- |
| Terminal bell, OS notification, or in-app sound | No, it stays on that computer | No | You are at the desk |
| Official Claude Code mobile push (Remote Control) | Yes, via the Claude app | Not as a general tool reply; you continue in Remote Control or return to the session | You already use Remote Control on a supported plan |
| Claude Code or Cursor hooks, or Codex `notify`, posting to ntfy, Pushover, or Slack | Yes, if you point the hook at a push or chat service | Not by default. Some community scripts add Allow/Deny for permission prompts | You want a reliable "come back" ping, including on a headless machine |
| MCP server that can call or text you (AGline is one example) | Yes, in that product's app or web client, not a regular phone line unless the product says it is a carrier (AGline is not) | Yes: spoken or typed replies return as text | The agent cannot continue without a human decision |

These can be combined. A quiet hook for "done" plus a call only for approvals is a common split.

## Built-in and official options

**Claude Code.** Remote Control can send a push to the Claude iOS or Android app when a long task finishes or when Claude needs a decision. Install the app, sign in with the same account, allow notifications, and in `/config` enable "Push when Claude decides" and/or "Push when actions required." Anthropic's docs say this is available on Pro, Max, Ultra, Team, and Enterprise plans, and that API keys are not supported. The process still has to run on a machine that stays awake.

**Cursor.** Settings include a completion sound and, since the 1.5 changelog, native OS notifications when a run finishes or input is required. Both happen on the computer running Cursor. Settings labels have moved, so search for `sound` and notification if the documented path is gone.

**Codex CLI.** A `notify` program in `~/.codex/config.toml` can play a sound or run any script when a turn completes. The TUI also has notification settings for events such as turn complete and approval requested (confirm the exact keys in your version). This is local unless your script posts somewhere else.

If you almost always stay at the machine, stop here.

## Hooks, ntfy, Pushover, and Slack

This is the default DIY path, and it is good enough for many people.

- Claude Code: put `Stop` and/or `Notification` hooks in `~/.claude/settings.json`. `Stop` is "the turn ended." `Notification` with matchers such as `permission_prompt` or `idle_prompt` is "I need you." A one-line `curl` to `ntfy.sh/your-secret-topic` is the usual example. Use a long, unguessable topic name on the public server.
- Cursor: add a `stop` hook in `~/.cursor/hooks.json` that curls ntfy or Slack. Community hooks exist if you do not want to write the script. User-level hooks do not run for Cursor cloud agents in the same way.
- Codex: point `notify` at the same kind of script.

Pushover is a reasonable paid alternative if you want an app with tighter delivery controls. A Slack incoming webhook is better if the team already lives in Slack, with the usual risk that a busy channel gets muted.

What this path does not do unless you build it: a free-form question, a spoken answer, and that answer landing back in the agent as the tool result.

## MCP notification and phone-call servers

An MCP server is a set of tools an agent can call. A notification-style MCP server includes tools such as "notify this person," "ask this person," or "call this number." The agent decides when to use them, which is different from a hook that always fires on `Stop`.

Several products exist in this category. This guide will not rank them and will not invent their prices. AGline, built by Ayushman Singh, is one of them. It gives the agent `call`, `poll_result`, `send_message`, and `read_replies` against a 10-digit AGline number. Your reply comes back as text. It is not a phone carrier: it cannot call a regular mobile number or send SMS. You answer in the AGline web app, Mac or Windows app, or Android APK (not on Google Play). There is no iPhone app; use Safari > Share > Add to Home Screen and turn on call notifications from My Number.

Setup in short:

1. Get a number at [https://agline.in](https://agline.in) (no account or email). The first number is free for 30 days, no card, then ₹199 per month. You can request a full refund within 7 days of the first payment ([pricing](https://agline.in/pricing), [refunds](https://agline.in/refund)).
2. Add `https://agline.in/mcp` to the client:

```bash
claude mcp add --transport http agline https://agline.in/mcp
codex mcp add agline --url https://agline.in/mcp
```

Cursor uses `~/.cursor/mcp.json` with `"agline": { "url": "https://agline.in/mcp" }`. Gemini CLI uses `~/.gemini/settings.json` with `"httpUrl": "https://agline.in/mcp"`. ChatGPT (developer mode) and the Claude app add it as a custom connector. Full steps: [https://agline.in/mcp](https://agline.in/mcp).

3. Tell the agent your 10-digit number once, and never to guess it. Test with: "Call my AGline number <number> and ask me one yes/no question to confirm this connection works."

Ask the agent to text when a task is done and to call only when it needs a decision. Keep the `thread_token` private. Optional agent keys, quiet hours, and call limits are on My Number.

## A practical default

1. Turn on the built-in sound or OS notification for the agent you use most.
2. If you leave the desk, add one hook or `notify` script to ntfy or Slack.
3. If the run actually blocks on you, add an MCP path that can return a reply, or stay in official Remote Control if that already covers your Claude Code setup.

If a tool only sends a ping, do not describe it as a conversation. If a tool only rings an in-app number, do not describe it as a carrier call. Those two distinctions will save you more time than swapping products.
