# Panelarr on one machine

Every Panelarr service in one Docker Compose stack:

| Service | What | Reached at |
|---|---|---|
| `server` | The Panelarr server (library, users, downloads) and its web app | http://localhost:8900 |
| `meta` | The metadata service, and its admin | http://localhost:8901 |
| `meta-mangabaka` | meta's MangaBaka plugin | inside the stack |
| `mihon-source` | Runs Mihon extensions, and its admin | http://localhost:8902 |
| `source-mihon` | The Panelarr source plugin for mihon-source | inside the stack |
| `postgres` | One PostgreSQL server: a database and a role per service (`meta`, `panelarr`) | inside the stack |

Optional, as profiles:

| Profile | Service | What |
|---|---|---|
| `search-typesense` | `typesense` | Search engine for meta (typo-tolerant, multilingual, facet counts) |
| `search-meilisearch` | `meilisearch` | The same with Meilisearch (MIT edition, analytics off) |
| `solver` | `flaresolverr` | Gets past anti-bot challenge pages for providers and sources |
| `vpn` | `gluetun` | A VPN connection offered as an HTTP proxy to the other services |
| `webview` | `webview` | A headless Chromium for Mihon sources that need a WebView |

Ports are published on **127.0.0.1 only**. Nothing else is published: the database, the plugins, the search engines, the browser and the other helpers are reachable only inside the stack's networks.

This folder expects the Panelarr checkouts next to it (`../meta`, `../meta-mangabaka`, `../mihon-source`, `../source-mihon`, `../source-api`, `../server`, `../web`): images are built from them until they are published. The server's image embeds the web app from `../web/dist`.

## What you need

- Docker with Compose v2.17 or newer (for `additional_contexts`).
- Disk, roughly: images and build caches 5 GB; meta's database about 7 GB for the full MangaBaka catalogue, plus 4 GB for its dump; Meilisearch about 3 GB or Typesense about 1 GB of RAM if you use one; and your library. Check with `docker system df`.
- RAM: about 3 GB for the core stack (mihon-source is capped at 1 GB), and up to 1 GB more with the `webview` profile.
- Node 24 and pnpm, to build the web app the server embeds (step 2).

## First run

1. **Secrets.** Generate them once:

   ```sh
   ./generate-secrets.sh
   ```

   It writes `.env` (database passwords, meta's admin token, secret keys, plugin and search keys) and `secrets/` (mihon-source's admin token and secret key, and the key the server uses with source-mihon). It never overwrites what exists. Keep both private and back them up with the volumes: the secret keys decrypt what the services store. Optional settings are listed in `.env.example`; add the ones you want to `.env`.

2. **The web app.** The server's image embeds the built app from `../web/dist`:

   ```sh
   (cd ../web && pnpm install --frozen-lockfile && pnpm build)
   ```

   Rebuild it, then the server (`docker compose up -d --build server`), whenever `../web` changes. Without it the server serves a placeholder page. `WEB_DIST` in `.env` points elsewhere if you build it somewhere else.

3. **Build and start** the core stack:

   ```sh
   docker compose up -d --build
   ```

   The first build takes a while (Go, the JVM build of mihon-source with its admin UI, and meta's admin UI). `docker compose ps` shows when everything is up. `source-mihon` can't reach mihon-source's API until step 5.

4. **meta.** Open http://localhost:8901 and sign in with `META_ADMIN_TOKEN` from `.env`.
   - Under **Clients**, create a client for the Panelarr server with the `admin` scope and copy its key (it is shown once).
   - The MangaBaka plugin syncs daily at 03:00 UTC. To fill the catalogue now: **Jobs → Sync mangabaka (dump) → Run now**. The first sync downloads the dump (about 4 GB) and takes several minutes; the Jobs page shows its progress.

5. **mihon-source.** Open http://localhost:8902 and sign in with the token in `secrets/mihon_admin_token.txt`.
   - Add the extension repositories you trust and install extensions.
   - Under **Clients**, create a client with the scopes `sources:read`, `sources:write` and `admin`, and put its key into `secrets/mihon_source_api_key.txt` (replacing the placeholder). Then:

     ```sh
     docker compose up -d --force-recreate source-mihon
     ```

6. **Panelarr.** Open http://localhost:8900. The first-run wizard asks for a **setup code**, so that only someone with access to this machine can create the admin account. The server logs it when it starts:

   ```sh
   docker compose logs server | grep 'first-run setup code'
   ```

   Capitals, spaces and dashes don't matter. Until there is an admin, each start makes a new code, so take the newest line. To choose the code yourself (for automated installs), set `PANELARR_SETUP_CODE` in `.env` to a random value of at least 16 characters (spaces and dashes not counted) and run `docker compose up -d server`; the log then only says that it is set. The wizard then creates your admin account and connects the metadata service: URL `http://meta:8901` and the client key from step 4. (Or set `PANELARR_META_URL` and `PANELARR_META_KEY` in `.env` and `docker compose up -d server` to fix the connection in the environment.) Next it offers to add the source plugin: URL `http://source-mihon:8904` and the key in `secrets/source_mihon_api_key.txt` (or later, under Admin → Plugins). Until meta's first sync has finished, Panelarr shows as degraded; that's expected.

## Optional parts

**A search engine for meta.** Add to `.env` `META_SEARCH_BACKEND=typesense` (or `meilisearch`) and start with the profile:

```sh
docker compose --profile search-typesense up -d
```

meta builds the index in the background on first start and answers from PostgreSQL until it is ready. You can also switch in meta's admin (**Integrations → Search engine**); settings saved there win over `.env`.

**A challenge solver.** `docker compose --profile solver up -d`, then in meta's and mihon-source's admin (**Integrations**) add a solver at `http://flaresolverr:8191`, put it on a network profile and assign it.

The solver opens pages of the sites it solves for, so it has a network of its own, `solver`, with mihon-source, meta's MangaBaka plugin, the server (which tests solvers from its settings) and gluetun on it. Pages opened by the solver can reach the server's login but not the database or meta. They can also reach mihon-source and the plugin (their APIs need a key), gluetun's proxy when it runs, the internet, and most likely your LAN and whatever this machine serves to it. Create your admin account (step 6) before you use the solver: until there is one, the setup code is what protects it.

- **Updating from a version without this network:** run `docker compose up -d` with every profile you use, or set `COMPOSE_PROFILES`. With `--profile solver` alone while gluetun is running, gluetun isn't recreated, and solving through its proxy fails until you name `vpn` too. If you leave out `solver` while a solver is running, it keeps working but stays on the old network, without any warning, and its pages still reach the database and meta.
- **Containers of your own** that call the solver join `solver` as well as `default` (in `compose.override.yaml`: `networks: [default, solver]`). A proxy of your own that the solver uses joins `solver` and not `default`: on `default` it would connect the two networks, and a page the solver opens through it could reach the database and meta.

**A VPN as a proxy.** Fill in your provider's settings in `.env` (see `.env.example` and the [gluetun wiki](https://github.com/qdm12/gluetun-wiki)), then `docker compose --profile vpn up -d`. In meta's and mihon-source's admin, use the proxy `http://gluetun:8888` in a network profile for the providers and sources that should go through the VPN. A solver that should solve from the VPN's address too goes on the same profile.

**What gluetun is closed to.** gluetun's proxy and control server are used by whatever can reach gluetun, which includes pages in the `webview` browser and pages opened by the challenge solver, so both files below matter even without `webview`. Two files in `gluetun/` limit them:

- `auth-config.toml` closes every route of the control server (port 8000): each answers `401`. Without it, a web page could stop or restart the VPN.
- `post-rules.txt` stops gluetun from opening connections outside the tunnel to `10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16`. So the proxy is not a way to the database, meta, the server, the browser's DevTools port or other private addresses.

What this doesn't cover:

- IPv6, and Docker networks with addresses outside those three ranges.
- Services reached directly, without gluetun: see the challenge solver above and the webview profile below.

The rules also apply to what you might want to reach: a VPN server with a private address, or a private subnet you allowed with `FIREWALL_OUTBOUND_SUBNETS`, no longer works. For a VPN server on a private address, add this as the last line of `gluetun/post-rules.txt`, with its address and port, and recreate gluetun (`docker compose --profile vpn up -d --force-recreate gluetun`). It opens that one destination only:

```
iptables -I OUTPUT -o eth+ -d <server address>/32 -p udp --dport <port> -j ACCEPT
```

For anything else, remove the matching line, knowing that this opens the range to the proxy.

If you have your own gluetun `auth/config.toml` or `post-rules.txt` (in a `compose.override.yaml`), a mount of yours at the same path replaces the file here: merge the two. If you mount a whole folder at `/gluetun` or `/iptables`, the files here still win; mount your own file at the exact path. If another container of yours uses the control server, give it a role in your own `auth/config.toml` (merged as above), because the file here closes every route.

**A browser for sources that need a WebView.** Some Mihon sources only work with a browser engine. This runs a headless Chromium that mihon-source drives; without it, and by default, those sources fail and everything else works. It needs a mihon-source checkout at commit `c8fd649` or newer (`git -C ../mihon-source pull`).

To turn it on, add `MIHON_WEBVIEW_URL=http://webview:9222` to `.env`, then:

```sh
docker compose --profile webview up -d --build
```

Check it in mihon-source's admin: **Integrations → Test** on the browser.

To turn it off, remove the variable from `.env` (and `webview` from `COMPOSE_PROFILES`, if it is there), then:

```sh
docker compose --profile webview rm -sf webview
docker compose up -d mihon-source
```

What to know before you turn it on:

- **Memory:** plan for up to 1 GB more (the container's limit). It takes about 110 MB idle, and about 500 MB was measured with two heavy pages.
- **Its port stays internal.** The browser's DevTools port (9222) has no login: whoever reaches it controls the browser and everything open in it. Don't publish it or put it behind a reverse proxy.
- **It runs pages from the sites of your sources**, so it has a network of its own, `webview`, with only mihon-source and gluetun on it: no database, meta or server. This doesn't cut it off from everything: its pages can reach the internet, mihon-source (whose admin and API need a token), gluetun's proxy when it runs, and most likely your LAN and whatever this machine serves to it, such as Panelarr with `APP_BIND=0.0.0.0`. Restrict that in your firewall if it matters.
- **With the `vpn` profile**, gluetun is on the browser's network and the others. What keeps that from undoing the separation is described above, under "What gluetun is closed to".
- **Proxies:** the browser connects to a source's proxy itself, so that proxy must be reachable from the `webview` network. `http://gluetun:8888` is. A proxy of your own that runs as a container joins `webview` too, and not `default`: on `default` it would connect the browser to the database and meta. If the solver uses it as well, it also joins `solver`.
- WebRTC in this browser is limited to proxied UDP (`--force-webrtc-ip-handling-policy`), so that pages can't send traffic around a source's proxy.

Several profiles combine: `docker compose --profile solver --profile vpn up -d`. Set `COMPOSE_PROFILES=solver,vpn` in `.env` to make them the default.

## Reaching Panelarr from other devices

Set `APP_BIND=0.0.0.0` in `.env` and `docker compose up -d server`. Anything beyond your LAN needs TLS: put a reverse proxy in front of port 8900 and set `PANELARR_BASE_URL=https://…`. Keep the admin ports (8901, 8902) local; reach them through SSH or a VPN if needed. By default Panelarr believes any private address about who the client is, so set `PANELARR_TRUSTED_PROXIES` in `.env` to your reverse proxy's address as the server sees it, or to `none` without a proxy ([what that changes](https://github.com/panelarr/server/blob/main/docs/configuration.md#trusted-proxies)).

## Single sign-on (optional)

Users can sign in with your own OpenID Connect provider next to their password. No provider is bundled; it stays off until you set `PANELARR_OIDC_ISSUER`. Every setting is in the server's [configuration docs](https://github.com/panelarr/server/blob/main/docs/configuration.md#single-sign-on-oidc).

1. Panelarr needs its public URL: set `PANELARR_BASE_URL` (see above).
2. At your provider, register a client (confidential, authorization code flow) with the redirect URI `<PANELARR_BASE_URL>/api/v1/auth/oidc/callback`, e.g. `https://panelarr.example.com/api/v1/auth/oidc/callback`. With `PANELARR_OIDC_LOGOUT=provider`, register `<PANELARR_BASE_URL>/login` as its post-logout redirect URI too.
3. Put the client secret in `secrets/panelarr_oidc_client_secret.txt` (`chmod 644`, like the other files there, so the server's non-root user can read it) and give it to the server as a Docker secret in a `compose.override.yaml` next to `compose.yaml` (Compose reads it automatically):

   ```yaml
   services:
     server:
       secrets: [panelarr_oidc_client_secret]
   secrets:
     panelarr_oidc_client_secret:
       file: ./secrets/panelarr_oidc_client_secret.txt
   ```

4. Add the issuer, client ID and `PANELARR_OIDC_CLIENT_SECRET_FILE=/run/secrets/panelarr_oidc_client_secret` to `.env` (the commented example in `.env.example`), then `docker compose up -d server`. The login page shows a "Sign in with SSO" button.

Existing users are never matched by name or email: each one links their login on their account page, and invites can be accepted with single sign-on. Password login keeps working, so an admin can always get in when the provider is down. To make single sign-on the way in for everyone else, link every user first, then set `PANELARR_OIDC_LOCAL_LOGIN=admins`; a user who hasn't linked is locked out (or, with auto-provisioning on, gets a second, empty account). With `PANELARR_OIDC_ADMIN_GROUPS` set, the provider decides who is admin: every single sign-on sets the user's role from those groups, overriding roles set in Panelarr (the last admin is never demoted).

## Day to day

```sh
docker compose ps                       # status and health
docker compose logs -f server meta      # logs
docker compose pull --ignore-buildable  # update the third-party images
docker compose up -d --build            # rebuild Panelarr's images from the checkouts and restart
docker compose down                     # stop (volumes stay)
```

Back up the volumes `postgres`, `meta`, `mihon-data`, `panelarr-config` and `panelarr-data`, together with `.env` and `secrets/`. Compose names them with the project prefix (`panelarr_postgres`, …); `docker volume ls` lists them. meta's dump volume (`mangabaka`) and the search engines' volumes can be rebuilt.

## Files

| Path | What |
|---|---|
| `compose.yaml` | The stack |
| `generate-secrets.sh` | Creates `.env` and `secrets/` |
| `.env.example` | Optional settings |
| `compose.override.yaml` | Your own additions, e.g. the single sign-on secret (not in git) |
| `gluetun/` | The firewall rules and control server settings of the `vpn` profile |
| `meta/meta.yaml` | meta's configuration: the MangaBaka provider, its schedule, the duplicates job |
| `postgres/10-databases.sh` | Creates the roles and databases on the first start |
