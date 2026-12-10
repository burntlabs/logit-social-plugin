# Logit Social for Claude

[Logit Social](https://logit.social) is a private journaling app for a more balanced life. This plugin connects Claude to your Logit account, so you can save a moment from a conversation to your journal, find an earlier entry, check what's on your plan, or turn something you said you'd do into a task, goal or habit.

You need a Logit account. It's free to start at [logit.social](https://logit.social).

## Install

### Claude on the web or desktop

1. Open [Customize → Plugins](https://claude.ai/customize/plugins).
2. Select **Add → Add marketplace** and enter `burntlabs/logit-social-plugin`.
3. Add **Logit Social**, connect it and sign in to Logit.

### Claude Code

```
/plugin marketplace add burntlabs/logit-social-plugin
/plugin install logit-social@burntlabs
```

Then run `/mcp`, choose **logit** and select **Authenticate** to sign in.

Logit shows what Claude is asking to do before you approve. Choose **Read only** if you don't want Claude to add or change anything.

## Try it

- `/logit-social:log` saves something from the conversation. You see a draft first.
- "Which life areas and Life Rings can I use for a journal entry?"
- "What's on my Logit plan today?"
- "Find the last time I wrote about running."
- "Add a task to pack my running shoes tomorrow."

## Your data

- The plugin talks to one service, `https://logit.social/mcp`. It runs no code on your computer and has no other destination.
- Claude sends Logit only what a request needs, such as the entry you approved or the words you searched for. Logit sends back only what you allowed on its sign-in page.
- New entries are private. Claude can't delete your journal, tasks, goals or habits.
- `/logit-social:log` always asks before it saves. For other requests, Claude's own permission settings decide whether it asks first.
- To disconnect, open Logit and go to **Self → Settings → Connected agents**. What you already saved stays.

[Privacy policy](https://logit.social/help/privacy) · [Terms](https://logit.social/help/terms)

## If something goes wrong

- **Claude can't see Logit:** in Claude Code, run `/mcp` and authenticate **logit** again. In the Claude app, reconnect it under connectors.
- **Claude can read but not save:** the connection is read only. Disconnect it in Logit, connect again and allow additions and updates.

For anything else, use [Logit support](https://logit.social/help/support).

## License

[MIT](LICENSE). The license doesn't cover the Logit name or logo.
