# hcloud_autoreset

Hard reset of Hetzner Cloud servers that hang: the API still reports them `running`, but they no longer answer on
a TCP port. The typical case is a VM that completed the shutdown of a reboot and then never restarted – the guest
is gone, the hypervisor keeps the VM "running", and the guest's shutdown watchdog doesn't reset it. Without help
the server stays like that until someone presses reset in the Cloud Console.

Run the role on a host **outside** the watched servers (it can't reset itself) that reaches them on the probed
address and reaches the Hetzner Cloud API.

- A systemd timer (`hcloud_autoreset_interval`) lists the servers of `hcloud_autoreset_label_selector`, probes
  every `running` one with a TCP connect (`hcloud_autoreset_probe_address`/`_port`) and resets a server that has
  been unreachable for `hcloud_autoreset_threshold` seconds (API action `reset`, like the power button).
- Guards: other states (`off`, `starting`, …) are never touched; at most one reset per server and
  `hcloud_autoreset_cooldown`; no reset at all while more than `hcloud_autoreset_max_unreachable` servers are
  unreachable at the same time (network problem, not a hung VM).
- Pause on the host: `touch /etc/hcloud-autoreset/disabled` (checks and metrics continue, resets are only
  logged); `hcloud_autoreset_dry_run: true` does the same from the inventory.
- Log: `journalctl -u hcloud-autoreset`. Metrics in `hcloud_autoreset_textfile_dir`: `hcloud_autoreset_api_up`,
  `hcloud_autoreset_unreachable_seconds`, `hcloud_autoreset_resets_total`, `hcloud_autoreset_last_reset_timestamp_seconds`,
  `hcloud_autoreset_last_run_timestamp_seconds`, `hcloud_autoreset_disabled`, `hcloud_autoreset_dry_run`.

The token can't be limited to servers (Hetzner tokens are per project, Read & Write) – give it its own token,
keep it out of the inventory and pass it from a secret store. It is stored as `/etc/hcloud-autoreset/auth-header`
(0600) and passed to curl as a header file, never on a command line.

All variables: [`defaults/main.yml`](defaults/main.yml).

```yaml
- hosts: management
  roles:
    - dreitier.linux.hcloud_autoreset
  vars:
    hcloud_autoreset_label_selector: cluster=example
    hcloud_autoreset_token: "{{ lookup('ansible.builtin.env', 'HCLOUD_AUTORESET_TOKEN') }}"
```
