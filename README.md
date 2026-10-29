# .github

The organisation's shared files:

- `.github/workflows/game.yml` is the reusable workflow every game repository
  calls. It checks `game.yaml`, builds and publishes to Pages. The tag `v1` is
  what game repositories pin.
- `workflow-templates/game.yml` is the five-line caller, offered under *Actions
  → New workflow* in every repository here.
- `profile/README.md` is the organisation's landing page.
- `CONTRIBUTING.md` is the guide for developers. GitHub links to it from every
  repository that has none of its own.

The `game.yaml` schema, the checker the workflow runs, and the registry all
live in the platform repository, `andrenijman-games/platform`. The workflow
fetches them from its `main` branch at run time, so they have one source.

## Releasing the workflow

A change every game can take without editing anything: commit, then
`git tag -f v1 && git push -f origin v1`. Anything else: tag `v2` and move the
template and the platform's `migrate.mjs` to it.
