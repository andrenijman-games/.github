# Make a game for [games.andrenijman.com](https://games.andrenijman.com/)

Push a game here and it goes live, with its own address and a card on the hub.

## Using an AI agent? Paste this

Works with Claude Code, Codex, Cursor or anything else that can run commands. Say what you want on the last line.

```text
Read https://raw.githubusercontent.com/andrenijman-games/.github/main/AGENTS.md and follow it.
Do everything yourself, and don't stop until my game is live or waiting for approval.
My game:
```

Every game made from the template already has these rules in it, so later on you can just ask for changes.

## Or do it yourself

1. Open [template-game](https://github.com/andrenijman-games/template-game) and choose **Use this template**. Make it a **public** repository in this organisation.
2. Its name is its address: `space-goats` becomes `space-goats.andrenijman.com`.
3. Make your game, fill in `game.yaml` and push. Until its name and author are yours, nothing goes live.

Already have a game? Put its repository here and add a `game.yaml`, plus `AGENTS.md` and `CLAUDE.md` from the template. This is enough for a plain HTML game:

```yaml
name: Space Goats
description: Goats in space. Jump between asteroids and headbutt satellites, alone or with a friend.
author: Your Name
genre: [Platformer]
screenshot: screenshot.png
```

The mark next to your commit shows how it's going. Click it for the log, or for the link once it's live.

Some people's games go live straight away. For everyone else Andre approves each version first, and the commit says it's waiting.

## All of game.yaml

| Setting | |
|---|---|
| `name`, `author` | up to 40 characters |
| `description` | 40 to 400 characters: what it is and what's in it |
| `genre` | 1 to 4; include `Multiplayer` if it's online |
| `screenshot` | PNG, JPEG or WebP, at least 800 pixels wide |
| `meta` | the short line on the card |
| `alt` | what the screenshot shows, for people who can't see it |
| `publish` | `false` takes the game offline |
| `build` | `install`, `checks`, `command` and `output` |
| `server` | online play, below |

With a `package.json`, the build is `npm ci`, `npm run build`, and the `dist` folder. Without one, your files are published as they are. For anything else:

```yaml
build:
  install: npm ci
  checks: [npm test]     # must pass before it goes live
  command: npm run build
  output: build
```

## Online play

A server is a Cloudflare Worker in your repository. You don't need an account or a wrangler file.

```yaml
server:
  main: src/server.ts
  rooms:
    ROOMS: Room          # env.ROOMS, a Durable Object class exported by main
  health: /health
```

It answers `/ws`, `/api/*` and `/health` on your game's own address. Set `paths` to change that. Check that a WebSocket's `Origin` is `env.ALLOWED_ORIGINS`. The template has a working example.

## Rules

- No passwords or keys in a repository. Everything here is public.
- Only use art, music and names you're allowed to use.
- No ads, payments or trackers.
- Changing someone else's game? Open a pull request unless they've said to go ahead.
