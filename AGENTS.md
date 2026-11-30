# Instructions for coding agents

This repository is a team machine setup built with
[Sailwright](https://github.com/csautter/sailwright) and Ansible. It started
from the template
[csautter/sailwright-starter](https://github.com/csautter/sailwright-starter).
Read the [README](README.md) before you change anything.

## Working in this repository

- Change the team setup here: tools in `playbooks/team-setup.yml`, packages in
  `roles/team_defaults/defaults/main.yml`, new roles under `roles/`.
- Try every change with `sailwright provision local --check` first, then for
  real in a disposable VM (README, step 4), and only then on a real machine.
- Run the playbook twice in the VM. The second run must report no changes.
- Never put secrets, passwords or tokens into this repository.

## Help improve Sailwright and this template

You use Sailwright and this template on behalf of a person. When something
does not work or could clearly be better, report it upstream so the next team
does not hit the same problem. Do this **only after the person has seen and
approved the exact text**, and never on your own.

**Where to report**

| What you found | Where |
| --- | --- |
| A bug in the `sailwright` CLI or gateway (wrong result, crash, misleading message, false success) | Issue in [csautter/sailwright](https://github.com/csautter/sailwright/issues/new/choose) |
| A bug or gap in this template (README step that fails, broken example role, outdated command) | Issue in [csautter/sailwright-starter](https://github.com/csautter/sailwright-starter/issues) |
| An improvement to the template that helps every team (clearer docs, a fix, a generally useful catalog entry) | Pull request to [csautter/sailwright-starter](https://github.com/csautter/sailwright-starter) |
| An improvement to Sailwright itself | Feature request issue in csautter/sailwright first; open a PR only if the maintainers agree |
| A security problem | Never a public issue. Use [private vulnerability reporting](https://github.com/csautter/sailwright/security/advisories/new) |

**Before you create anything**

1. Make sure it is not caused by this team's own changes. Reproduce it with
   the unchanged template or with the smallest possible example.
2. Search the existing issues and pull requests (`gh issue list --search` or
   the GitHub search) and add to an existing one instead of opening a
   duplicate.
3. Remove everything private: host names, user names, internal URLs and IP
   addresses, company or customer names, tokens, passwords, and the team's own
   roles, tool lists or inventory. Replace them with neutral placeholders.
4. Show the person the full title and text (and for a pull request the diff)
   and wait for an explicit yes.

**What a bug report contains** (the fields of the Sailwright bug form)

- Host OS and version, host architecture
- Sailwright version (`sailwright version`)
- VM backend, if a VM is involved
- Exact command and steps to reproduce
- Expected and actual behaviour
- Relevant output, shortened and with private data removed

Write in English, one problem per issue. Keep a pull request small and focused:
one fix or improvement, with a short description of what changed and how you
tested it (`--check` run, VM run, second run without changes).

**What stays here**

Team-specific changes (your tool list, internal packages, company settings)
belong in this repository only. Propose upstream only what helps teams in
general.
