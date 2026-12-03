# CLAUDE.md – ansible-roles

Ansible collection `dreitier.linux` of dreitier, consumed by dreitier/basement (locally `../basement`,
`ansible/` there; its CLAUDE.md has the architecture and rules). Communicate with the user (Thomas) in German;
code, comments and docs are in English.

## Rules

- The repository is public: no host names, internal URLs, addresses or schedules of a consumer in roles, tests
  or docs. Such values are role variables, set in the consumers' inventories.
- One role per directory under `roles/`, one version for the whole collection (semantic-release, tags `x.y.z`).
  PR titles are Conventional Commits with the role as scope (`fix(alloy): …`); a renamed or removed variable, a
  new required variable or a default that changes existing hosts is `feat!`/`fix!`.
- Files a role writes on hosts keep their paths and names. A rename needs a task that removes the old file
  (see `os_updates_debian_obsolete_conf_files`).
- Every variable: prefix `<role>_`, default and comment in `defaults/main.yml`, type in
  `meta/argument_specs.yml`. Registered/internal variables: `_<role>_…`.
- Modules from `ansible.builtin` where possible; another collection must be a dependency in `galaxy.yml`.
- Check before finishing: `pre-commit run -a` (ansible-lint), `ansible-playbook tests/render.yml`. Roles are
  not run here – real runs (`--check --diff`, then apply) happen from the consuming project and stay with Thomas.
