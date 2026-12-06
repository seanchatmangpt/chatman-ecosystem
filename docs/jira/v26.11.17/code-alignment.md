# code-alignment — chatman-ecosystem v26.11.17

Standing: PASS

## Identity
- Path: `/Users/sac/chatman-ecosystem`
- Branch at generation: docs/v27927-closed-manufacture-loop
- HEAD: d086574c5f628b9e776f12767867ad48399dab4b
- Tracked files: 13403
- Tracked docs markdown: 1423

## Build manifests (tracked at the commit above)
- `Cargo.toml`
- `Makefile`
- `ggen.toml`
- `.tool-versions`
- `AGENTS.md`
- `README.md`

## Top-level layout (tracked file counts)
- `.`: 33
- `.artifacts`: 2
- `.clap-noun-verb`: 2
- `.claude`: 2
- `.github`: 159
- `apps`: 6
- `artifacts`: 1
- `benchmarks`: 5
- `books`: 519
- `catalog`: 19
- `contracts`: 2
- `crates`: 18
- `dd-ui`: 4
- `docs`: 1461
- `extensions`: 5
- `integrations`: 14
- `migration`: 77
- `ontology`: 11
- `platform-console`: 6359
- `receipts`: 211
- `reference-implementations`: 61
- `release`: 653
- `schemas`: 2
- `scripts`: 2398
- `soc2`: 9
- `status`: 19
- `telemetry`: 4
- `tests`: 1307
- `upstream`: 2
- `validation`: 25
- `verification`: 6
- `views`: 4
- `west`: 3

## Prior doc waves
- `docs/jira/v26.9.24`
- `docs/jira/v26.9.25`
- `docs/jira/v26.11.16`

## Falsifiers
- Any tracked path above absent at HEAD, or a count differing from `git ls-files`.
- HEAD sha not equal to or an ancestor of the live HEAD.

## Acceptance
```bash
python3 ~/zcode-cli/scripts/docs_v261117.py validate /Users/sac/chatman-ecosystem
```
Expected: exit 0 and `PASS`.

## See Also
- `~/zcode-cli/scripts/docs_v261117.py`
