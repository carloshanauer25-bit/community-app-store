# Hermes Community App Store

Three independent Hermes Agent instances for Umbrel.

## Install

1. In Umbrel, open **App Stores** and add this repository as a community app store:
   `https://github.com/carloshanauer25-bit/community-app-store`
2. Install **Hermes Edson** (new), **Hermes Mathias**, or **Hermes Edson** (legacy).
3. Open the app, sign in or configure a model provider, and start using it.

Each instance has its own data directory under Umbrel's app data folder, so the
agents do not share chats, workspaces, or settings.

## Files

- `umbrel-app-store.yml` — store ID and name.
- `hermes-edson/`, `hermes-edson-2/`, `hermes-mathias/` — one app per folder, each with
  `umbrel-app.yml` and `docker-compose.yml`.

The new **Hermes Edson** app (`hermes-edson-2/`) builds a separate instance from
the official `nousresearch/hermes-agent:latest` image and exposes the browser Webapp
on port 9120 through Umbrel's app proxy on port 18793. The legacy apps use the
Umbrel-built image and their own proxy ports 18791 and 18792.
