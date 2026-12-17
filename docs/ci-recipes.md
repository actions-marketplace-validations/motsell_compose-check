# CI/CD and Container Recipes for MOTSELL Compose Check

Copy-paste examples for running `@motsell/compose-check@0.2.1` inside GitLab CI, Forgejo Actions, Woodpecker CI, and ephemeral `node:22-alpine` containers.

All examples run the checker offline against normalized `docker compose config --format json` snapshots. The checker never starts Docker, reads `.env`, or sends data over the network.

## Exit codes in CI

- `0`: Snapshot analyzed with no `important` review cues (`review` cues may still appear).
- `1`: One or more `important` review cues detected.
- `2`: Invalid arguments, unreadable file, symlink/special file rejected, or invalid JSON/configuration.

To keep `important` cues advisory while still failing on invalid input (`exit 2`), use `motsell-compose-check ... || test $? -eq 1`. Remove `|| test $? -eq 1` if you want `important` cues to fail the job.

## Security rules for CI snapshots

- Do not commit resolved secrets, `.env` values, or raw production `docker compose config --format json` dumps into Git or job artifacts.
- Use sanitized non-secret fixtures or generate and strip snapshots in a private step right before running the checker.
- Keep permissions read-only and do not run these checks on untrusted pull requests.

## GitLab CI (`.gitlab-ci.yml`)

Manual advisory check comparing two prepared snapshots (`source.json` and `destination.json`):

```yaml
compose-migration-preflight:
  stage: test
  image: node:22-alpine
  when: manual
  allow_failure: false
  script:
    - npm install -g @motsell/compose-check@0.2.1
    - motsell-compose-check --file ./migration/source.json --compare ./migration/destination.json --json || test $? -eq 1
```

For a single snapshot without comparison:

```yaml
    - motsell-compose-check --file ./migration/compose.normalized.json --json || test $? -eq 1
```

## Forgejo Actions (`.forgejo/workflows/compose-preflight.yml`)

Manual `workflow_dispatch` job using Node.js 22:

```yaml
name: Compose Migration Preflight

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  compose-check:
    runs-on: docker
    container:
      image: node:22-alpine
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
      - name: Compare normalized snapshots
        run: |
          npm install -g @motsell/compose-check@0.2.1
          motsell-compose-check --file ./migration/source.json --compare ./migration/destination.json --json || test $? -eq 1
```

## Woodpecker CI (`.woodpecker/compose-preflight.yml`)

Manual pipeline step on `node:22-alpine`:

```yaml
when:
  event: manual

steps:
  - name: compose-migration-preflight
    image: node:22-alpine
    commands:
      - npm install -g @motsell/compose-check@0.2.1
      - motsell-compose-check --file ./migration/source.json --compare ./migration/destination.json --json || test $? -eq 1
```

## Docker container (without installing Node.js on the host)

Pipe sanitized Compose JSON from your local shell into an ephemeral `node:22-alpine` container:

```sh
docker compose config --format json \
  | docker run --rm -i node:22-alpine sh -c 'npm install -g @motsell/compose-check@0.2.1 >/dev/null && motsell-compose-check --json'
```

Or run completely offline (`--network none`) from a local checkout of `motsell/compose-check`:

```sh
docker run --rm --network none -v "$PWD:/work:ro" -w /work node:22-alpine \
  node bin/compose-check.mjs --file examples/compose.json --json
```

## Other integrations in this repository

- **GitHub Action**: single-snapshot review via `motsell/compose-check@<commit-sha>` (see [README](../README.md#optional-github-action-for-a-manual-migration-review)).
- **Dev Container Feature**: `ghcr.io/motsell/compose-check/compose-check:0.2.1` ([release archive and checksum](https://github.com/motsell/compose-check/releases/tag/devcontainer-v0.2.1)).
- **Buildkite plugin (v0.1.0)**: [motsell/compose-check-buildkite-plugin](https://github.com/motsell/compose-check-buildkite-plugin/tree/08fc1f857acee2c977f5e20c746e3589414367f1).

## Next step when moving to a Linux VPS

- English: [Docker Compose VPS plans in Germany and Finland](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=repository&utm_campaign=compose_check_20261218&utm_content=ci_recipes_en#order) · [Migration disk-fit worksheet](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=repository&utm_campaign=compose_check_20261218&utm_content=ci_recipes_disk_en#migration-disk-fit)
- Русский: [Тарифы VPS для Docker в Германии и Финляндии](https://motsell.com/ru/vps-docker?utm_source=github&utm_medium=repository&utm_campaign=compose_check_20261218&utm_content=ci_recipes_ru#order) · [Калькулятор места на диске](https://motsell.com/ru/vps-docker?utm_source=github&utm_medium=repository&utm_campaign=compose_check_20261218&utm_content=ci_recipes_disk_ru#migration-disk-fit)
- Moving one Linux Compose project with one PostgreSQL database? Write to `support@motsell.com` with your setup summary (without passwords, keys, or database dumps) for a preliminary compatibility assessment before ordering.
