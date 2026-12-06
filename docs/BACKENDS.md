# Backends

Every outside source Palace talks to, the credential it needs, and what would remove that credential.
Names of environment variables only; values live in your shell or `.env` (never committed, see `.env.example`).
With nothing set, Palace runs offline on the synthetic demo palace and calls nothing (preview mode).

## Model providers

| Tier | Source | Account | Token | Token-less by | Rights / caveats | Status |
|---|---|---|---|---|---|---|
| 1 | Meterless Nightshift (Nemotron through its NVIDIA provider) | a Nightshift install; its upstream NVIDIA account | `METERLESS_API_KEY` (or `METERLESS_RUNTIME_TOKEN`): the local runtime's token; the `rt-local` placeholder is refused | not removable here: Nightshift issues the runtime token. Its upstream key stays inside Nightshift, so Palace itself holds no cloud key on this route | model terms are NVIDIA's; usage is billed to Nightshift's upstream account | live; primary when `METERLESS_BASE_URL` is set |
| 1 | Nebius Token Factory (Nemotron nano / super / ultra) | Nebius AI Studio account | `NEBIUS_API_KEY` (bearer) | the Meterless route above, or a local Nemotron behind any OpenAI-compatible URL (`NEBIUS_BASE_URL`); no keyless Token Factory exists | pay-per-token; model ids are retired on Token Factory's schedule (the Nov 2026 move is in `config.py`), `palace models` checks them | live; used when `METERLESS_BASE_URL` is unset or `PALACE_PROVIDER=tokenfactory` |

## Records

| Tier | Source | Account | Token | Token-less by | Rights / caveats | Status |
|---|---|---|---|---|---|---|
| 2 | Zetaris (the organisation's records) | a Zetaris tenant | `ZETARIS_TOKEN` + `ZETARIS_ORG_ID` (API token), or `ZETARIS_EMAIL` + `ZETARIS_PASSWORD` (a login that mints a 15-minute token, renewed in `adapters/zetaris.py`) | prefer the API token: it removes the stored password; nothing removes the token itself | records are the organisation's; load only data you may share with the model provider (FAILURES.md lists the Zetaris findings) | optional; off when `ZETARIS_BASE_URL` is unset (answers come from memory alone) |

## Memory

| Tier | Source | Account | Token | Token-less by | Rights / caveats | Status |
|---|---|---|---|---|---|---|
| 3 | a palace-daemon serving the synthetic demo palace | none (self-hosted) | `PALACE_API_KEY` (sent as `X-API-Key`) | a daemon run without a key on a throwaway host; `config.py` refuses forbidden and private-network hosts unless `PALACE_ALLOW_HOSTS` names them | synthetic demo data only, never a real personal palace | optional; the built-in demo palace needs no daemon |

## Changed

- 2026-12-06: first version (token inventory: Token and Token-less by columns per source).
