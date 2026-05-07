# forgelink-demo

This is the **demo target repo** for [Forgelink](https://github.com/Codeseys-Labs/forgelink) — a Hermes Agent plugin that bidirectionally mirrors a Hermes Kanban to git forge issue trackers.

## What is this repo for?

This repo exists so Forgelink's Phase 1 spike (and later phases) has a real, public place to mirror kanban tasks during end-to-end testing. Most issues you see here are auto-created by Forgelink test runs and mostly auto-closed by them too.

Don't open issues here unless you're contributing to Forgelink itself — file actual bugs against [Codeseys-Labs/forgelink](https://github.com/Codeseys-Labs/forgelink) instead.

## Labels

The full set of `agent:*`, `needs:*`, `tenant:*` labels is pre-seeded:

| Label | Meaning |
|---|---|
| `agent:triage` | Kanban: task in triage column |
| `agent:todo` | Kanban: task in todo column |
| `agent:ready` | Kanban: task ready for dispatcher |
| `agent:running` | Kanban: worker is running on it |
| `agent:done` | Kanban: completed by worker |
| `agent:archived` | Kanban: archived |
| `needs:human` | Kanban: blocked, needs human input |
| `tenant:default` | Tenant filter (multi-tenant Forgelink installs) |

## How it's used

- During Phase 1 spike runs: Forgelink mirrors a kanban task here, posts heartbeat comments, transitions labels, and finally closes the issue with `agent:done`.
- During Phase 2+ testing: webhook deliveries from this repo flow back into the Forgelink test gateway.

## Cleanup

Stale issues older than 30 days are bulk-closed periodically. If you see a 1000-issue flood, that's a Forgelink test gone wrong — file the bug against `Codeseys-Labs/forgelink`, not here.

## Don't take this seriously

Issues here aren't real problems. The `Bot` user activity is automated. Move on.
