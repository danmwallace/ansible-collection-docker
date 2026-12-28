# danmwallace.docker.adguard

Deploys [AdGuard Home](https://github.com/AdguardTeam/AdGuardHome), a network-wide DNS server and ad blocker, as a Docker Compose stack under `/opt/docker/adguard`. The container is joined to the external `proxy_network` and exposes Traefik labels so the web UI is served on the configured hostname; standard DNS, DHCP, DoT, DoQ, and DoH ports are published directly on the host.

## Requirements

- Ansible >= 2.16
- `community.docker` collection on the controller
- Target host with Docker (or a Docker-compatible runtime) installed
- An external Docker network named `proxy_network` (typically provisioned by the Traefik role)
- An `ansible` user and `docker` group on the target host — the role chowns the data directories to `ansible:docker`

## Role Variables

| Variable | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `adguard_hostname` | str | yes | — | Public hostname Traefik routes to the AdGuard Home web UI. |
| `adguard_bind_address` | str | no | `{{ ansible_host }}` | Host address the published ports bind to. Set it to the host's LAN IP so DNS is only reachable internally. |
| `adguard_version` | str | no | `"v1.0.3"` | Image tag for `adguard/adguardhome`. Read [Upgrading from 0.107](#upgrading-from-0107) before the first 1.x run. |
| `adguard_deploy` | bool | no | `true` | When `false`, renders the compose project under `/opt/docker/adguard/` without starting or restarting the stack (molecule uses this). |

## Dependencies

None declared in `meta/main.yml`. In practice the target host needs Docker and an external `proxy_network` (typically from a Traefik role).

## Example Playbook

```yaml
- hosts: dns_servers
  become: true
  roles:
    - role: danmwallace.docker.adguard
      vars:
        adguard_hostname: adguard.example.com
```

## Published Ports

| Port | Protocol | Purpose |
| --- | --- | --- |
| 53 | tcp + udp | Standard DNS |
| 67 | udp | DHCP server |
| 853 | tcp + udp | DNS-over-TLS |
| 5443 | tcp + udp | DNS-over-HTTPS |
| 8853 | udp | DNS-over-QUIC |

Web UI is reached via `https://{{ adguard_hostname }}` through Traefik (port 80 inside the container).

## Upgrading from 0.107

AdGuard Home migrates its own config; there is nothing to edit. Two things to know:

- **Rollback needs the old config.** On first start, 1.x rewrites `AdGuardHome.yaml` from schema 34 to 35, and 0.107.x then exits with `unknown current schema version 35`. Before the upgrade the role copies the file to `/opt/docker/adguard/data/conf/AdGuardHome.yaml.pre-v1` (root, 0600). To roll back, pin the old version so the role does not start 1.x again, then restore the copy:

  ```sh
  # adguard_version: "v0.107.80" in the inventory first
  sudo docker stop adguard
  sudo cp -p /opt/docker/adguard/data/conf/AdGuardHome.yaml.pre-v1 /opt/docker/adguard/data/conf/AdGuardHome.yaml
  # then re-run the play
  ```

- **Old HTTP API endpoints are gone.** 1.0.0 removed endpoints that were already deprecated, such as `/control/stats_info`, `/control/querylog_info`, `/control/blocked_services/list` and `/control/safesearch/enable`. Check exporters, dashboards and scripts that call the API. The full list is in the [v1.0.0 release notes](https://github.com/AdguardTeam/AdGuardHome/releases/tag/v1.0.0).

New installs default to Cloudflare upstreams instead of Quad9. Existing upstreams are kept.

## License

MIT
