---
schema_version: 1
type: overview
confidence: told
synced_at: <SHA>
---

# Architecture

> The big picture: stack, layers, how a request/job flows, and the business value chain.
> Filled by `meta/setup.md`. Keep high-level — link to modules/shared for detail.

## Stack
_(See the Project Profile in `CLAUDE.md`. Summarize here: language/framework, ORM/datastore,
jobs, frontend, API surfaces, auth, search — and per-branch differences.)_

## Layers
_(Controllers → services/models → jobs → datastore; engines; where business logic lives.)_

## Request lifecycle
_(Middleware → routing → controller → auth/tenancy switch → action → response. Note the
tenancy switch point and whether it restores.)_

## Job lifecycle
_(Enqueue → Sidekiq worker → side effects. Note tenancy in background context.)_

## Value chain
_(The business flow end-to-end, naming the modules each step lives in.)_
