# CLAUDE.md

Guidance for Claude Code and other AI assistants working in this repository.

## Repository status

This repository is currently a stub. As of the most recent commit (`6695c09 Initial commit`), it contains only:

- `README.md` — a single-line placeholder (`# ansible`)
- `.git/` metadata

There is no Ansible content, tooling configuration, CI pipeline, or test harness yet. When asked to add code, scaffold the structure described below rather than assuming it already exists.

## Intended purpose

The repository name (`ansible`) and remote (`jaysingh1987/ansible`) suggest this will host Ansible automation content — playbooks, roles, inventories, and possibly collections. Treat new work as bootstrapping that project.

## Recommended structure (when adding content)

Follow the standard Ansible layout so the project stays compatible with `ansible-playbook`, `ansible-lint`, and Molecule out of the box:

```
ansible/
├── ansible.cfg              # Project-local config (inventory path, roles_path, etc.)
├── requirements.yml         # Galaxy roles & collections
├── inventories/
│   ├── production/
│   │   ├── hosts.yml
│   │   ├── group_vars/
│   │   └── host_vars/
│   └── staging/
│       ├── hosts.yml
│       ├── group_vars/
│       └── host_vars/
├── playbooks/
│   └── site.yml
├── roles/
│   └── <role_name>/
│       ├── defaults/main.yml
│       ├── handlers/main.yml
│       ├── meta/main.yml
│       ├── tasks/main.yml
│       ├── templates/
│       ├── vars/main.yml
│       └── molecule/default/   # optional role tests
├── collections/             # if packaging reusable content
└── tests/
```

Keep secrets out of the repo. Use `ansible-vault` for encrypted variables and reference vault files from `group_vars/*/vault.yml`.

## Conventions to follow

- **YAML**: 2-space indent, start files with `---`, prefer lowercase boolean `true`/`false`, quote strings only when needed (Jinja expressions, leading special chars, version numbers).
- **Task naming**: every task needs a clear `name:`. Use imperative phrasing (`Install nginx package`).
- **Idempotence**: tasks must be safe to re-run. Prefer modules over `command`/`shell`; when shell is unavoidable, set `changed_when` / `creates` / `removes`.
- **Variables**: `snake_case`. Scope tightly — role defaults for overridable values, role `vars/` for internal constants, group/host vars for environment-specific values.
- **Modules**: prefer fully qualified collection names (`ansible.builtin.copy`, not `copy`) for forward compatibility.
- **Handlers**: name them as nouns/actions (`restart nginx`) and notify them from tasks that change configuration.
- **Role dependencies**: declare in `meta/main.yml` or import via `requirements.yml` — don't copy role code between roles.

## Development workflow

Once tooling is added, the expected loop is:

```bash
# Install dependencies
ansible-galaxy install -r requirements.yml

# Syntax + lint
ansible-playbook playbooks/site.yml --syntax-check
ansible-lint

# Dry-run against an inventory
ansible-playbook -i inventories/staging playbooks/site.yml --check --diff

# Apply
ansible-playbook -i inventories/staging playbooks/site.yml

# Role-level tests
cd roles/<role_name> && molecule test
```

If `ansible-lint`, `yamllint`, or `molecule` aren't configured yet, add their config files (`.ansible-lint`, `.yamllint`, `molecule/`) alongside the code they validate rather than in a separate commit.

## Git workflow

- Default branch: `main`.
- Feature branches follow the pattern used by automation: `claude/<topic>-<suffix>` for AI-authored changes, or `feature/<topic>` / `fix/<topic>` for human work.
- Commit messages: short imperative subject (<72 chars), blank line, optional body explaining *why*. Reference issues with `#<num>` when applicable.
- Don't commit: `*.retry`, `.vault_pass`, decrypted vault files, `*.pyc`, `.venv/`, editor swap files. Add a `.gitignore` when the first such file would otherwise be tracked.
- Never commit plaintext secrets. If one is added accidentally, rotate the secret — removing the commit is not sufficient.

## Pull requests

- Create PRs only when the user explicitly asks.
- Keep changes scoped; a PR that introduces a role should not also refactor an inventory.
- Include a test plan: which playbook was run, against which inventory, in check mode or for real.

## When extending this file

Update `CLAUDE.md` whenever a new convention becomes load-bearing — for example, when CI is added, when a linter is configured with non-default rules, or when the directory layout diverges from the recommendation above. Keep the "Repository status" section accurate so future agents can tell at a glance whether the project has moved past the stub stage.
