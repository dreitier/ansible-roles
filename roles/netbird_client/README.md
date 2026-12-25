# netbird_client

NetBird client on a Debian or RHEL-family host (e.g. Rocky, Amazon Linux 2023), e.g. a routing peer: package from
NetBird's repository, pinned by `netbird_client_version`, service running.

- **Debian**: APT repository (deb822, replaces a one-line `netbird.list` from cloud-init or a hand-made install),
  package on dpkg hold.
- **RHEL family**: DNF repository, left disabled – only this role uses it, so `dnf upgrade` and dnf-automatic never
  touch the package.

- **Upgrades** only through `netbird_client_version`. The package's postinst restarts the service, so the host's
  NetBird connections (and a routing peer's routes) drop for a few seconds.
- **Registration** (optional): only while `netbird status --check ready` fails. With `netbird_client_setup_key`
  the role runs `netbird up` (setup key from a temporary file, plus management URL, WireGuard port, host name);
  without it the role fails, so a host that lost its login doesn't go unnoticed. An enrolled host is never
  registered again – `netbird_client_wireguard_port` and the other registration values don't change it.
- **Local metrics** (`netbird_client_local_metrics`): the client's own Prometheus endpoint, default
  `127.0.0.1:9191/metrics` – for a local scraper such as role [`alloy`](../alloy) (`alloy_extra_scrapes`). The CLI
  applies it only while the client is down, so switching it on an enrolled host runs `netbird down && netbird up`
  once (connections drop for a few seconds); after that the endpoint answers and the task is skipped.

All variables: [`defaults/main.yml`](defaults/main.yml).

```yaml
- hosts: gateways
  roles:
    - dreitier.linux.netbird_client
  vars:
    netbird_client_management_url: https://netbird.example.com
    netbird_client_wireguard_port: 51821
```

```bash
# a new or rebuilt host: setup key on the command line, never in the inventory
ansible-playbook netbird.yml --limit <host> -e netbird_client_setup_key="$(<command that prints the key>)"
```

The first run has to be a real one: in check mode the package repository is not written yet, so the package
can't be found.
