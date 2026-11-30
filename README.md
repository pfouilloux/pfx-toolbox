# pfx-toolbox

Plugin marketplace for Claude Code and omp. This repo is the catalog; each
plugin lives in its own repository.

## Install

Add the marketplace once:

```bash
# Claude Code
claude plugin marketplace add pfouilloux/pfx-toolbox

# omp
omp plugin marketplace add pfouilloux/pfx-toolbox
```

Install `techwriter`:

```bash
claude plugin install techwriter@pfx-toolbox
omp plugin install techwriter@pfx-toolbox
```

## Plugins

| Plugin | What it does | Status |
|---|---|---|
| `techwriter` | Author and check technical documentation — READMEs, contributor guides, code comments, rustdoc pages, ADRs — in plain prose. | v0.1.0 ([source](https://gitlab.com/pfxdev/ai/techwriter)) |
| `adr-writer` | Writes and maintains Architecture Decision Records. | Planned; no install yet. |

## License

EUPL-1.2. See [LICENSE](LICENSE).
