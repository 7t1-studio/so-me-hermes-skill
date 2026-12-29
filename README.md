# Social media studio skill for AI agents

An [Agent Skill](https://agentskills.io) that lets your AI agent work in your
[Social media studio](https://so-me.studio) workspace: schedule and publish posts, keep drafts, upload
media, answer messages and comments, and read analytics on your connected social accounts.

## Install

```bash
npx skills add 7t1-studio/so-me-hermes-skill
```

The command asks which of your agents should get the skill. Claude Code, Codex, Cursor, Gemini CLI,
GitHub Copilot, Kimi Code, OpenCode, Goose, Qwen Code and dozens of others are on its list.

[Hermes Agent](https://hermes-agent.nousresearch.com/) has a command of its own:

```bash
hermes skills install 7t1-studio/so-me-hermes-skill/so-me-studio
```

## What you need

- A Social media studio account on a paid plan or its 7-day trial ([pricing](https://so-me.studio/pricing)),
  with your social accounts connected at https://app.so-me.studio/accounts.
- One of these:
  - our MCP server connected in your agent, `https://api.so-me.studio/mcp/assistant`
    ([steps for each app](https://docs.so-me.studio/mcp/overview)), or
  - the command line tool and an API key from
    [Settings › API](https://app.so-me.studio/settings?tab=api):

    ```bash
    npm install -g @social-media-scheduler/cli
    export SOME_API_KEY=sk_live_...
    ```

## Try it

- "Which social accounts do I have connected?"
- "Schedule this for my LinkedIn Page on Monday at 9:00: …"
- "Turn this blog post into a five-part thread and save it as a draft."
- "What is waiting in my inbox?"

## What is in here

```
skills/so-me-studio/
├── SKILL.md      what the agent reads
├── tools.md      the list of tools
└── examples/     four worked examples
```

Questions: support@so-me.studio · [Privacy](https://so-me.studio/privacy-policy) ·
[Terms](https://so-me.studio/terms-and-conditions)
