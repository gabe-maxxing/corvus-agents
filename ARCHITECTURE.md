# Corvus Agents architecture

Corvus Agents is a fork of T3 Code. The upstream [MIT license](LICENSE) and copyright remain in place. The fork follows [T3's trademark policy](TRADEMARK.md) for branding and keeps its changes in this repository.

The requested `docs/internals/overview.md` does not exist on the upstream branch. Read [AGENTS.md](AGENTS.md), the [architecture overview](docs/internals/01_architecture.md), [providers](docs/internals/03_providers.md), and [environment authentication](docs/internals/04_environment-auth.md).

The Node server owns execution and SQLite-backed thread state. A pure orchestrator decides events. EventSink commits events, projections, and outbox effects in one transaction. EffectWorker runs provider and Git effects after commit. Web, Electron, and React Native clients share connection and environment logic in `packages/client-runtime`. Wire contracts are in `packages/contracts`. Provider instances own separate settings, runtime state and authentication. The driver identifies the vendor, while the instance ID identifies the seat.

Hub talks to the server through T3's local `thread start` and `thread show` commands, which use authenticated MCP with short-lived local sessions. Hub keeps its own graph and bus projection. The provider CLI owns its sign-in. Use separate Claude config directories and separate Codex homes for independent sessions. Set up Cursor, Grok and OpenCode through their supported provider flows. Hub config contains seat labels, instance IDs and model slugs.

Keep the Hub-managed server loopback-only by default. Pair your phone with a trusted environment through T3's documented remote access and device approval. Keep the project's default runtime mode restrictive and approve actions in T3 when prompted.

## Upstream sync

The weekly workflow merges upstream/main into the fork. Set an optional fine-grained `UPSTREAM_SYNC_TOKEN` limited to this fork with contents and workflows write when an upstream merge changes workflow files. Enable **Corvus upstream sync** in this fork's Actions settings if GitHub disabled workflows on creation. Failed merges create a single fork issue for an agent to resolve on a branch. Keep PRs in this fork.
