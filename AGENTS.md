## How we work

- **Corrections become checks:** a mistake corrected twice becomes a lint,
  type or test whose error names the fix; delete the prose once it lands.
  `scripts/agent_ratchet.py` fails any new suppression or uncited TODO.
- Simplest correct fix at the root cause, not the smallest diff. Later agents
  copy band-aids.

## Agent skills

### Issue tracker

GitHub Issues on `gr8monk3ys/media-core`, via the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

The five canonical roles, label string equal to role name. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context layout: `GLOSSARY.md` + `docs/adr/` at the repo root, neither written yet. See `docs/agents/domain.md`.
