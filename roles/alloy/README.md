# alloy

Grafana Alloy on a Linux host outside a Kubernetes cluster (RHEL family or Debian): package from Grafana's
repository, pinned by `alloy_version`.

- Metrics: embedded unix exporter as `job="node-exporter"`, incl. the textfile collector (`alloy_textfile_dir`,
  filled by role [`os_updates`](../os_updates)) and extra scrape targets on the host (`alloy_extra_scrapes`) →
  Prometheus remote write.
- Logs: systemd journal (labels `host`, `unit`, `level`) and extra log files (`alloy_extra_log_files`) → Loki;
  logfmt fields of selected units as structured metadata (`alloy_journal_logfmt_metadata`).

Required: `alloy_prometheus_write_url`, `alloy_loki_push_url`. All variables: [`defaults/main.yml`](defaults/main.yml).

```yaml
- hosts: gateways
  roles:
    - dreitier.linux.alloy
  vars:
    alloy_prometheus_write_url: https://prometheus.example.com/api/v1/write
    alloy_loki_push_url: https://loki.example.com/loki/api/v1/push
    alloy_metric_labels:
      cluster: gateway
```

The first run has to be a real one: in check mode the package repository is not written yet, so the package
can't be found. `alloy_firewall_sources` needs firewalld on the host.
