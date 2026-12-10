# Reducer agent skill

Lets a coding agent push text or a link into a [Reducer](https://reducerai.com) show's
inbox, so it is read aloud in your private podcast feed: a spoken recap of a session,
or "add this to tomorrow's brief".

## Install

Claude Code, Codex, Cursor and other agents ([skills.sh](https://skills.sh)):

```sh
npx skills add timariyehorg/reducer-skill -g
```

OpenClaw ([ClawHub](https://clawhub.ai)):

```sh
openclaw skills install @quiteliderally/reducer-podcast
```

Or copy [`skills/reducer/SKILL.md`](skills/reducer/SKILL.md) into your agent's skills
folder, e.g. `~/.claude/skills/reducer/SKILL.md`.

## Setup

Set two environment variables:

- `REDUCER_API_KEY`: an API key from https://app.reducerai.com/keys
- `REDUCER_SHOW`: the slug of the show to push to, e.g. `daily-brief`

Then ask your agent for a spoken summary of what it did.
