# ansible-roles

Ansible collection `dreitier.linux`: roles for Linux hosts outside the Kubernetes clusters – the part of the
infrastructure that OpenTofu can't reach after a host exists. Used by
[dreitier/basement](https://github.com/dreitier/basement) (private); inventories, playbooks and host variables
stay in the consuming projects.

| Role | What | Hosts |
| --- | --- | --- |
| [`alloy`](roles/alloy) | Grafana Alloy: node metrics incl. textfile collector → Prometheus remote write, systemd journal and extra log files → Loki | RHEL family, Debian |
| [`os_updates`](roles/os_updates) | Automatic security updates (dnf-automatic / unattended-upgrades), reboot policy per host, update metrics and the reboot sentinel for kured | RHEL family (dnf 4 and dnf5), Debian |
| [`journald`](roles/journald) | Size limit and storage mode of the systemd journal | any systemd host |
| [`netbird_client`](roles/netbird_client) | NetBird client: package pinned, service, optional registration with a setup key | Debian, RHEL family |
| [`hcloud_autoreset`](roles/hcloud_autoreset) | Hard reset of Hetzner Cloud servers that hang (API: running, guest unreachable), e.g. after a reboot that never completed | RHEL family, Debian |

Every role documents its variables in `defaults/main.yml` and validates them when it starts
(`meta/argument_specs.yml`).

## Using the collection

The collection is installed from git, pinned by its tag, together with its dependency `ansible.posix`:

```yaml
# requirements.yml
collections:
  - name: https://github.com/dreitier/ansible-roles.git
    type: git
    version: 1.0.0
```

```bash
ansible-galaxy collection install -r requirements.yml
```

```yaml
# playbook
- name: Alloy
  hosts: gateways
  roles:
    - dreitier.linux.alloy
```

Renovate's `ansible-galaxy` manager bumps the tag in `requirements.yml`.

To try a change before it is released, install a checkout over the pinned version:

```bash
ansible-galaxy collection install --force <path>/ansible-roles
```

## Releases

[semantic-release](https://github.com/semantic-release/semantic-release) through the shared action
[`dreitier/shared-ci-components/semantic-release`](https://github.com/dreitier/shared-ci-components)
(`.github/workflows/release.yml`, `release.config.cjs`): on every push to main the Conventional Commits since the
last tag decide the next version – `version` in `galaxy.yml`, `CHANGELOG.md`, tag `x.y.z`, GitHub release,
committed by dreitier-release-bot. One version for the whole collection.

- PRs are squash-merged, the PR title is the commit message (checked by `pr-title / Conventional Commit`), with
  the role as scope: `fix(alloy): …`.
- `feat` → minor, `fix`/`perf`/`build(deps)` → patch, `feat!`/`BREAKING CHANGE` → major. Breaking: a renamed or
  removed variable, a changed default that alters hosts, a new required variable.

## New role

1. `roles/<name>/` with `tasks/main.yml`, `defaults/main.yml` (every variable prefixed `<name>_`, with a comment),
   `meta/main.yml`, `meta/argument_specs.yml` and a short `README.md`.
2. No project-specific values in the role: host names, URLs and schedules belong to the consumers' inventories.
   A value without a sensible default is `required: true` in the argument spec.
3. Versions of software the role installs get a `# renovate:` comment on the line above (`renovate.json`).
4. Add the role to the table above, to `tests/syntax.yml` and to `render_roles` in `tests/render.yml`.

## Development

```bash
pre-commit install          # ansible-lint (profile production), actionlint, renovate config, file checks
pre-commit run --all-files
ansible-playbook tests/render.yml   # argument specs + templates, rendered to /tmp/ansible-roles-render
```

The ansible-lint hook builds its own environment and needs Python 3.15 on PATH (`language_version` in `.pre-commit-config.yaml`).

CI (`ci.yml`) runs the same hooks (`Lint`) and builds and installs the collection, resolves its roles and renders
the templates (`Build`). The roles are not executed in CI – test changes from a consuming project with
`--check --diff` against a real host. Dependencies: Renovate (`renovate.json` on top of the presets in
dreitier/shared-ci-components; run centrally from dreitier/basement, PRs on Mondays).
