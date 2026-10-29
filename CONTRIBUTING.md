# Making a game for games.andrenijman.com

Every game here is its own repository in this organisation. You write the game
and one file, `game.yaml`. Push to the default branch and the platform does the
rest:

- builds it and publishes it at `https://<your-game>.andrenijman.com/`
- puts the site's access guard in front of it (accounts, bans, visit counts)
- gives it a card on [games.andrenijman.com](https://games.andrenijman.com/)
- deploys its relay if it has online play

You never handle a Cloudflare account, a DNS record or a deploy key.

## Starting

1. **Use the template.** On
   [template-game](https://github.com/andrenijman-games/template-game), click
   *Use this template*, and create the repository in this organisation.
2. **Ask Andre to register it.** He adds `registry/<slug>.yaml` to the platform
   repository. That decides your game's address (`<slug>.andrenijman.com`)
   and whether it may run a relay. Until then, every push is still checked and
   built, but nothing is published.
3. **Fill in `game.yaml`** and push.

To bring an existing game instead, add `game.yaml` and
`.github/workflows/game.yml` from the template to it.

## game.yaml

Editors with the YAML extension check this file as you type, thanks to the
schema line at the top. In full:

```yaml
schema: 1
publish: true            # false takes the game offline; nothing else changes

name: Scoop Trouble      # as players see it
description: >-          # one or two factual sentences, for search engines (50–400 chars)
  A free co-op pixel-art arcade puzzle game for 1 to 4 players: ...
meta: Co-op arcade puzzle · 1–4 players · online rooms   # the line on the hub card
genre: [Co-op, Arcade, Multiplayer]   # up to 4; "Multiplayer" if there is online play
screenshot: .github/game-card.png     # PNG, exactly 1000×525 or 2000×1050
alt: "Scoop Trouble in play: three scoops in a snowy maze, bugs around them"
label: Play Scoop Trouble, a free co-op arcade game   # the card link's accessible name

credit: made by Ana      # optional, shown on the card and the game's page
author:                  # required unless Andre made the game
  type: Person           # or Organization
  name: Ana
  url: https://github.com/ana
account: optional        # none | optional | required (required makes players sign in first)

build:
  node: 22
  install: npm ci        # null if there is no package.json
  setup: []              # e.g. ["npx playwright install --with-deps chromium"]
  checks: ["npm run check", "npm test"]   # must pass, or nothing is published
  command: npm run build # null to publish the files as they are
  output: dist           # the folder to publish; "." for a plain static site
```

With `output: "."` everything except `.git`, `.github` and `node_modules` is
published, so keep the screenshot in `.github/`.

## Online play: the relay

A relay is a Cloudflare Worker with Durable Objects, in your repository. Add it
to `game.yaml` and the platform writes its configuration and deploys it:

```yaml
relay:
  main: src/worker/index.ts           # the Worker's entry
  durableObjects:
    - { binding: ROOMS, class: Room }
    - { binding: LOBBIES, class: Lobbies }
  migrations:                         # append only; never edit a deployed tag
    - tag: v1
      new_sqlite_classes: [Room, Lobbies]
  vars: { MAX_PLAYERS: "8" }          # optional plain settings; never secrets
  watch: ["src/worker/**", "src/shared/**"]   # changes that mean a redeploy
  health: /health                     # must answer 200
```

It is served at `https://<slug>-relay.andrenijman.com`, and gets
`ALLOWED_ORIGINS=https://<slug>.andrenijman.com`. Check every WebSocket
upgrade's `Origin` against it. If the registry allows it, you also get a
`NETLOG` binding: call `env.NETLOG.record("<slug>", log)` when a match ends,
and Andre's lag dashboard shows it.

**Relay deploys wait for Andre's approval.** It is code running on his
Cloudflare account, so he reads the change first. Changes to the rest of the
game don't wait.

You never write `wrangler.jsonc` for production. For `wrangler dev`, keep one
locally with the same bindings.

## Rules

- **Your game, your repository.** You can push to it. You can't change its
  settings, its Pages domain or other people's repositories.
- **No secrets in repositories**, including in `vars`. If the game needs one,
  ask Andre.
- **No service workers.** The guard removes them. A cached game could keep
  running for a banned player.
- **Players are watched by the guard.** Every visit to your game is logged the
  same way as the rest of the site (see
  [the privacy page](https://games.andrenijman.com/_guard/privacy)). Don't add
  trackers or analytics of your own.
- **Nothing anyone else owns.** No ripped assets, music or names you have no
  right to use. Homages are fine when they say so (`credit:`).
- **Keep it free.** No payments and no ads of your own. The hub runs the only
  ads.

## When something fails

The *game* workflow's summary names every problem in `game.yaml` at once. If
it says the repository is not in the registry, or that a relay isn't allowed,
that's Andre's side: open an issue on the platform repository.
