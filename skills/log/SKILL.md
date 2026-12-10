---
name: log
description: Save something from this conversation to the person's private Logit journal, with any tasks, goals or habits they committed to. Use when they ask to log, journal or save something in Logit. Shows a draft and waits for a yes before saving.
argument-hint: "[what to save]"
---

# Log to Logit

Draft a private journal entry from this conversation, show it, and save it once the person says yes.

What they asked to save: $ARGUMENTS

If that is empty, use the part of the conversation they pointed to, or the conversation as a whole.

## Draft

1. Call `logit_reference_data`. Use only the Life Ring and life area ids it returns.
2. Write the journal entry:
   - **Text:** what happened, in the first person, in the person's own words where you can. Keep it short.
   - **Minutes:** the time they said it took. If they didn't say, ask, or leave it out. Never estimate.
   - **Life Ring:** Connect, Act, Reflect or Learn.
   - **Life area:** the part of life it was about. Any area can go with any ring.
   - **Tags:** one to three themes.
3. Add a follow-up only where the person said they would do something:
   - a **task** is one thing to do;
   - a **goal** is something they can finish;
   - a **habit** is something they keep doing.

Work from this conversation only. Leave out passwords, keys and other people's private details.

## Ask, then save

Show the draft and ask whether to save it. The person can change or drop any part.

After a yes, save the journal entry with `logit_log_journal_event`, then each follow-up with `logit_create_task`, `logit_create_goal` or `logit_create_habit`. Give every call its own `idempotency_key` and reuse that key if you retry the same call.

Then say what was saved. If something wasn't, say which part and why.

## If it doesn't work

- **Not signed in:** in Claude Code, run `/mcp`, choose **logit** and select **Authenticate**. In the Claude app, connect **logit** under connectors.
- **Permission refused:** the connection is read only. Reconnect and allow additions and updates on the Logit page.
