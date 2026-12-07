# os_updates

Automatic OS updates on RHEL-family hosts (dnf-automatic, dnf 4 and dnf5) and Debian (unattended-upgrades):
security updates are installed every night, everything else stays a planned, manual step.

- Schedule per host: `os_updates_on_calendar` (required, systemd OnCalendar, always with a time zone) and
  `os_updates_randomized_delay`.
- Reboots: `os_updates_reboot: true` reboots the host after an update run when it needs one. Kubernetes nodes
  keep `false` – kured reboots them on the sentinel `/run/reboot-required`, which this role maintains on
  RHEL-family hosts too.
- Metrics (textfile collector, hourly and after every run): `os_updates_pending{type}`, `os_reboot_required`,
  `os_updates_last_run_success_timestamp_seconds`, `os_updates_pending_after_run{type}`,
  `os_updates_metrics_timestamp_seconds`. Role [`alloy`](../alloy) or a node_exporter picks them up from
  `os_updates_textfile_dir`.

All variables: [`defaults/main.yml`](defaults/main.yml).

```yaml
- hosts: all
  roles:
    - role: dreitier.linux.os_updates
      vars:
        os_updates_on_calendar: "*-*-* 03:00 UTC"
```
