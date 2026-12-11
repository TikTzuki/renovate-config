# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) presets for TikTzuki's repos. Renovate runs as the
Mend-hosted GitHub App; each repo has a `renovate.json` that extends a preset here.

| Preset | Use in `extends` | What it does |
|---|---|---|
| `default.json` | `github>TikTzuki/renovate-config` | Monthly (1st, 00:00–06:59 Asia/Ho_Chi_Minh), all non-major updates in one PR, majors one PR each, 3-day release age, security fixes any time, actions pinned to SHAs, our own images (`tiktuzki/*`, `tiktzuki/*`) ignored. No automerge. |
| `dormant.json` | `github>TikTzuki/renovate-config:dormant` | Add for dormant or study repos: updates wait on the Dependency Dashboard until you tick them. |

New repos: Renovate's onboarding PR suggests `github>TikTzuki/renovate-config` automatically,
because this repo is named `renovate-config` and has a `default.json`.

This repo must stay **public**: presets in a private repo are not guaranteed to be readable by
the hosted app. It holds no secrets.

Check a change before pushing:

```bash
npx --yes --package renovate renovate-config-validator default.json dormant.json
```
