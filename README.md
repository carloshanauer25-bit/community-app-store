# Hermes Community App Store

Two independent Hermes Agent instances for Umbrel.

## Install

1. In Umbrel, open **App Stores** and add this repository as a community app store:
   `https://github.com/carloshanauer25-bit/community-app-store`
2. Install **Hermes Edson** or **Hermes Mathias**.
3. Open the app, sign in or configure a model provider, and start using it.

Each instance has its own data directory under Umbrel's app data folder, so the
two agents do not share chats, workspaces, or settings.

## Files

- `umbrel-app-store.yml` — store ID and name.
- `hermes-edson/`, `hermes-mathias/` — one app per folder, each with
  `umbrel-app.yml` and `docker-compose.yml`.

The apps use the official Umbrel-built Hermes image
(`ghcr.io/getumbrel/hermes-agent-umbrel:v1.0.2-1`) and expose the Hermes web
app through Umbrel's app proxy on ports 18791 and 18792.