# danmwallace.docker.traefik

Deploys [Traefik](https://traefik.io/) as a Docker Compose stack under `/opt/docker/traefik`, configured with the Cloudflare DNS-01 challenge so it can issue Let's Encrypt wildcard certificates without exposing port 80 to the issuer. Renders three config files (docker-compose.yml, traefik.yml static config, dynamic_conf.yml middleware/TLS options) plus `traefik.env`, which holds the Cloudflare token, touches `letsencrypt/acme.json` (the ACME store, on the container's `/letsencrypt` mount) with 0600 permissions, creates the external `proxy_network` Docker network used by all proxied services, and brings the stack up.

Traefik does not mount the engine socket. A `traefik-socket-proxy` container ([tecnativa/docker-socket-proxy](https://github.com/Tecnativa/docker-socket-proxy)) is the only one that does, and Traefik's Docker provider reads the API through it at `tcp://traefik-socket-proxy:2375` over an internal-only network. The proxy refuses every write (`POST=0`) and every endpoint the provider does not read.

The Traefik dashboard answers only on the host's `127.0.0.1:8081` by default (`traefik_dashboard_local_port`). `traefik_dashboard_via_hostname: true` also serves it on the configured hostname over the `websecure` (443) entrypoint (router `traefik` → service `api@internal`), optionally behind basic auth and an IP allowlist. See [Dashboard](#dashboard).

## Requirements

- Ansible >= 2.16
- `community.docker` collection on the controller
- Target host with Docker (or a Docker-compatible runtime) installed
- An `ansible` user and `docker` group on the target host — the role chowns all rendered files to `ansible:docker`
- A Cloudflare API token with **Zone:DNS:Edit** for the zones whose certificates Traefik will issue

## Role Variables

| Variable | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `traefik_hostname` | str | yes | — | Public hostname of the `traefik` router. Serves the dashboard (`api@internal`) when `traefik_dashboard_via_hostname` is `true`. |
| `traefik_cloudflare_api_token` | str | yes | — | Cloudflare API token with Zone:DNS edit rights, used for DNS-01. **Supply from vault.** Rendered only into `traefik.env` (root, 0600). |
| `traefik_cloudflare_email` | str | yes | — | Email Let's Encrypt associates with issued certificates and Cloudflare's `CF_API_EMAIL`. |
| `traefik_version` | str | no | `v3.8.3` | Image tag for `traefik`. |
| `traefik_https_bind_address` | str | no | `0.0.0.0` | Address 443 is published on. An empty string publishes without an address: Docker's default of every IPv4 and IPv6 interface. |
| `traefik_dashboard_local_port` | bool | no | `true` | Serve the dashboard over plain HTTP on the host's `127.0.0.1:8081`. `false` drops the port, entrypoint and router. See [Dashboard](#dashboard). |
| `traefik_dashboard_via_hostname` | bool | no | `false` | Attach the router for `traefik_hostname` to the dashboard (`api@internal`). When `true`, also set one or both of the lists below; with neither, anyone who can reach 443 can read it. |
| `traefik_dashboard_basic_auth_users` | list[str] | no | `[]` | htpasswd lines (`user:hash`) allowed to log in to the dashboard, on 443 and on `127.0.0.1:8081`. **Supply from vault.** Empty adds no login. |
| `traefik_dashboard_ip_allowlist` | list[str] | no | `[]` | IPs or CIDRs allowed to reach the dashboard on 443, checked before basic auth. Empty allows any address. |
| `traefik_extra_env` | dict | no | `{}` | Extra container environment, `NAME: value`, rendered sorted and verbatim (do not quote values). For lego provider options such as `LEGO_DISABLE_CNAME_SUPPORT: "true"`. Rendered into `docker-compose.yml`, which `--diff` shows, so never put secrets here. |
| `traefik_deploy` | bool | no | `true` | When `false`, renders the compose project under `/opt/docker/traefik/` without starting or restarting the stack (molecule uses this). |
| `traefik_socket_proxy_version` | str | no | `3.4@sha256:4b1720d61e834edd1045a6ea10ed1695d86a61b9e84ea4a4fd07069298cc8fd2` | Image tag for `ghcr.io/tecnativa/docker-socket-proxy`, the read-only socket proxy, as `tag@sha256:<digest>`. Keep it on the same pin as `arcane_socket_proxy_version`; Renovate bumps both. |

## Dependencies

None declared in `meta/main.yml`. In practice the target host needs Docker installed (e.g. via `community.docker` or a separate Docker-install role).

## Example Playbook

```yaml
- hosts: proxy_servers
  become: true
  roles:
    - role: danmwallace.docker.traefik
      vars:
        traefik_hostname: traefik.example.com
        traefik_cloudflare_api_token: "{{ vault_traefik_cloudflare_api_token }}"
        traefik_cloudflare_email: ops@example.com
```

## What the Role Does

1. Ensures `/opt/docker/traefik` exists (owned `ansible:docker`, 0755).
2. Renders `traefik.env` (root:root, 0600) with `CF_DNS_API_TOKEN`. The task sets `no_log: true` and `diff: false`, so the token never reaches Ansible output.
3. Ensures the external `proxy_network` Docker network exists and reads its gateway, the only address admitted to the local dashboard port.
4. Renders `docker-compose.yml`, `traefik.yml`, and `dynamic_conf.yml` (each 0600, owned `ansible:docker`). The compose file loads the token with `env_file: ./traefik.env` and holds no secret.
5. Ensures `/opt/docker/traefik/letsencrypt/` exists and touches `letsencrypt/acme.json` (root, 0600) without overwriting an existing one. Traefik's ACME `storage` is `/letsencrypt/acme.json`, on that mount.
6. Brings the stack up via `community.docker.docker_compose_v2`: `traefik-socket-proxy`, then `traefik`.

`docker compose up` recreates Traefik when `docker-compose.yml` or `traefik.env` changes. A `Restart traefik compose project` handler restarts it when only `traefik.yml` or `dynamic_conf.yml` changes; it is skipped when `up` already recreated the container in the same run, so one change starts Traefik once.

## Dashboard

The dashboard and its read-only API list every router, backend address, middleware and certificate resolver, so by default the role serves them only on the host itself. From another machine, use an SSH tunnel and open <http://localhost:8081/dashboard/>:

```sh
ssh -L 8081:127.0.0.1:8081 <host>
```

- The router answers only for the names `localhost` and `127.0.0.1`.
- Only clients on the host get in. Inside Docker the entrypoint listens on every network Traefik joins, so the router also has an allowlist (`dashboard-local-allowlist`) that admits only the `proxy_network` gateway, the address host clients arrive from. Other containers get a 403.
- The role reads that gateway on each run. If `proxy_network` is recreated with another subnet, re-run the role, or `127.0.0.1:8081` answers 403. With `traefik_deploy: false` the role can't read it and renders a config that refuses everyone.

To serve it on 443 as well:

```yaml
traefik_dashboard_via_hostname: true
traefik_dashboard_ip_allowlist:
  - 192.168.70.0/24
traefik_dashboard_basic_auth_users:
  - "{{ vault_traefik_dashboard_user }}"   # one htpasswd line, user:hash
```

Create the htpasswd line with `htpasswd -nB admin` (`httpd-tools` on Fedora, `apache2-utils` on Debian/Ubuntu). Store it as printed: the hash goes into `dynamic_conf.yml`, not a compose label, so its `$` signs must **not** be doubled.

- On 443 with both lists set, a request must pass both: the allowlist first (403), then the login (401).
- The allowlist matches the address Traefik sees. Docker can replace the client's address with the bridge gateway's, for example for IPv6 clients on an IPv4-only network or for connections from the host itself. Check the client address of another routed app in `docker logs traefik` before relying on it; Traefik does not log requests to the dashboard.
- The task that renders `dynamic_conf.yml` sets `diff: false`, so `--diff` never prints the hashes.

## Docker API access

```
  /var/run/docker.sock
          |  (ro,z bind mount; the only container that has it)
  +-------v--------------+   traefik_socket_net    +-----------+
  | traefik-socket-proxy |<--- internal: true -----|  traefik  |---- proxy_network ---- apps
  | GET/HEAD allowlist   |   tcp://...:2375        | :443 ingress
  +----------------------+   (no host port)        +-----------+
```

The proxy allows only what Traefik v3's Docker provider calls (checked against `pkg/provider/docker` at v3.8.2): `_ping`, `version`, `events`, and `containers` (list and inspect). `POST=0` refuses every write. Everything else, including `NETWORKS`, `SERVICES`, `TASKS`, `INFO`, `IMAGES`, `EXEC` and `VOLUMES`, is `0`.

- **Residual risk.** `CONTAINERS=1` is a whole section in the proxy: besides list and inspect it allows `GET` on `/containers/{id}/logs`, `/archive` and `/export`. A compromised Traefik can still read any container's labels, environment, logs and files. It can no longer create, start, exec into or change anything, so it is not root on the host. Removing that read access means replacing the Docker provider with file-provider routes.
- **Swarm.** The role uses the standalone `docker` provider. A swarm provider would also need `SERVICES`, `TASKS`, `NETWORKS` and `NODES`; the role does not support it.
- **Do not attach the proxy to `proxy_network`** or publish 2375. Any container that can reach the proxy gets the same read access as Traefik.

## Notes

- **Upgrading from 2.1.x or earlier:** `traefik_dashboard_via_hostname` defaulted to `true` with no login (#115). It now defaults to `false`, so a host that did not set it loses the dashboard on `https://<traefik_hostname>`, and Traefik is recreated once. `127.0.0.1:8081` was published before but nothing listened behind it; it now serves the dashboard. To keep it, see [Dashboard](#dashboard). Hosts that already set `false` are recreated once as well: Traefik no longer gets any router labels, so it stops redirecting `traefik_hostname` to itself and requesting a certificate for it.
- **Upgrading from 2.0.3 or earlier:** Traefik used to mount `/var/run/docker.sock` itself (#99). The first run after upgrading starts `traefik-socket-proxy`, creates the `traefik_traefik_socket_net` network, and recreates Traefik without the socket and with the new provider endpoint, so HTTPS is down for a few seconds. Afterwards, check that Traefik still discovers its routers:

  ```sh
  # No docker.sock in Traefik's mounts.
  sudo docker inspect traefik --format '{{ json .Mounts }}'
  # Nothing: the proxy refused none of Traefik's requests.
  sudo docker logs --since 10m traefik-socket-proxy 2>&1 | grep ' 403 '
  # Every <name>@docker router you expect (needs traefik_dashboard_local_port; add
  # -u <user> if traefik_dashboard_basic_auth_users is set).
  curl -s http://127.0.0.1:8081/api/http/routers | jq -r '.[].name'
  ```
- **Upgrading from 2.0.2 or earlier:** the Cloudflare token was rendered inline in `docker-compose.yml`, so any `--diff` run that changed that file printed it (#80). From 2.0.3 it lives in `/opt/docker/traefik/traefik.env` (root, 0600). The first run after upgrading creates `traefik.env` and rewrites `docker-compose.yml`. The container's resolved environment does not change, so compose leaves it running. That first run's diff still shows the old file's token as a removed line, so run it without `--diff`. Rotate the token if it ever appeared in diff output.
- `traefik.env` is root-only. Run `docker compose` in `/opt/docker/traefik` as root (or with `sudo`), since compose must read it.
- **Upgrading from 2.0.0 or earlier:** the ACME `storage` was the relative path `acme.json`, which Traefik resolves inside the container's own filesystem, not on the `./letsencrypt` mount. Certificates were therefore lost, and re-requested from Let's Encrypt, every time the container was recreated; the `/opt/docker/traefik/acme.json` the role touched was never mounted. From 2.0.1 the store is `/opt/docker/traefik/letsencrypt/acme.json`. The first start after upgrading requests certificates once more; an existing `letsencrypt/acme.json` is kept. The old top-level `acme.json` is unused and can be deleted.

- Other roles in this collection (arcane, adguard, baserow, grafana) all attach to `proxy_network` and expect this role (or an equivalent) to have provisioned it.
- The static config includes an HTTP-to-HTTPS redirection on port 80, but only 443 and 8081 are published in the compose file. If you want the redirect to work over port 80 from the public internet, uncomment the `80:80` port mapping in `templates/docker-compose.yml.j2`.

## License

MIT
