# Building a game here: the guide for AI agents

You are working on a browser game for [games.andrenijman.com](https://games.andrenijman.com/). The person you work for may not code, so do the whole job yourself: build it, test it, push it, and stay until it is live or waiting for approval. Ask them only about what the game should be, and for logins you can't do.

## How it works

- Each game is one **public** repository in the `andrenijman-games` organisation. The repository's name is its address: `space-goats` is `space-goats.andrenijman.com`. Use 2 to 30 lowercase letters, numbers and single dashes.
- A push to the default branch deploys it. There is nothing to set up: no workflow, no hosting account, no keys, no wrangler deploy.
- `game.yaml` describes the game. Every setting is in the [schema](https://raw.githubusercontent.com/AndreNijman/games-site/main/platform/game.schema.json), and the [organisation's page](https://github.com/andrenijman-games) explains them.

## Start

You need `git`, Node 22 or newer, and `gh` logged in as the person (`gh auth status`).

New game:

```sh
gh repo create andrenijman-games/<name> --public --template andrenijman-games/template-game --clone
```

The first commit gets a red mark, because `game.yaml` still has the starter's name and author. That's expected: it goes live once you've made the game and filled those in.

Existing game: put it in a public repository in the organisation, then add `game.yaml`, a screenshot, and `AGENTS.md` and `CLAUDE.md` from the [template](https://github.com/andrenijman-games/template-game). Before the first push, look through the files **and the git history** for keys and passwords, because all of it becomes public.

Before changing a game that exists, `git pull` and read its `AGENTS.md`. Other people's agents work here too.

## Before every push

1. **Play it.** Open the game in a real browser, use its controls, and get through a round. Check that the console has no errors and that it fits a phone-sized screen. For online play, use two tabs in the same room.
2. **Check it** the way the deploy will. Fetch the checker once, outside the game's folder:

   ```sh
   git clone --depth 1 https://github.com/AndreNijman/games-site games-platform
   cd games-platform && npm ci
   ```

   Then, each time (`git pull` in it now and then):

   ```sh
   node <path to games-platform>/platform/try.mjs <path to the game>
   ```

3. **Look at what you are committing.** No keys, no `.env`, no `node_modules`, nothing unrelated.

If a check fails, fix the cause. Don't delete the test or remove it from `game.yaml`.

## After every push

The job isn't finished when the push is. Look at the commit's status until it stops saying it is building:

```sh
gh api repos/andrenijman-games/<name>/commits/$(git rev-parse HEAD)/status --jq '.statuses[0] | {state, description, target_url}'
```

| It says | Do this |
|---|---|
| nothing yet | Wait. If there's still nothing after 20 minutes, tell the person. |
| `pending`, building | Wait and look again every 30 seconds or so. |
| `pending`, waiting for Andre's approval | You're done. Tell the person that Andre has to approve it. |
| `success` | Open the live address, play it, and give the person the link. |
| `failure` | Open the run in `target_url` and read why: `gh run view <number> -R AndreNijman/games-site --log-failed`. Fix it and push again. If Andre rejected it, don't push it again; tell the person, so they can ask what to change. |
| `error` | The game is live but its card on the hub isn't updated. Tell the person to let Andre know. |

Never tell the person it is live unless you opened the address and saw the new version.

## Rules

- **Don't work around approval.** Don't ask for someone else's login, push as someone else, or have a trusted person push your work to skip it.
- **Only this game.** Don't push to anyone else's repository unless the person says its owner agreed. Open a pull request instead.
- **Never force-push or rewrite history** on the default branch, and never delete, rename, transfer or make private a repository unless the person asks for exactly that. Renaming changes the address.
- **No secrets anywhere.** The repository, its history and `game.yaml` are public. If one gets in, tell the person to revoke it; deleting the file isn't enough.
- **Only use what's allowed.** Make the art, sound and music, or use freely licensed ones and credit them in the README. No copied characters or brands.
- **No ads, payments, trackers or sign-ups,** and don't collect personal details.
- **Don't add deploy workflows, a hosting config or analytics.** The platform ignores or doesn't need them.

## Doing it well

- Keep changes small and commit each one with a message that says what changed for players.
- Keep game rules in plain functions apart from drawing, and test those. List the tests under `build.checks` so a broken version can't go live.
- Commit `package-lock.json`. The build runs `npm ci`, which needs it.
- Take the screenshot from the running game, at least 800 pixels wide, and retake it when the look changes. Write `alt` to match.
- Don't leave placeholder text: the name, description, author and page title must be this game's.
- Files can be 25 MB each at most. Compress images and audio so the game opens quickly.
- Support keyboard and touch where the game allows it, with a visible way to start, restart and mute.

## Online play

- The server is one Cloudflare Worker in the repository, set under `server` in `game.yaml`. The template has a working one with rooms.
- It runs on the game's own address. Connect with `location.host`, never a fixed address.
- Refuse a WebSocket whose `Origin` isn't `env.ALLOWED_ORIGINS`.
- The server decides what is true: check every message, limit its size and rate, and never trust a score or position because the browser sent it.
- Show what's happening when someone disconnects, and reconnect.
- Removing or renaming a class under `rooms` leaves its saved data behind. Tell the person before you do it.
