# grumpyLab

grumpyLab runs a home lab as code. Terraform creates the virtual machines on Proxmox VE, Ansible configures the hosts, and the whole platform is described in Git so that it can be built again from bare hardware, a repository, and a few secrets kept offline. AI agents do most of the writing and testing, under written specifications and guardrails; one person decides and merges.

It is a working lab first, and it is shared on purpose: the code and the rules are public, while the facts of any one installation stay in that installation's own private configuration.

## Who it is for

- People who run a home lab, or small infrastructure, and want to rebuild it from code rather than by hand.
- Anyone curious how agents can do the work while a person keeps the decisions.
- Anyone who wants to borrow a role, a module, or an idea.

## Where to start

1. [Getting started](https://github.com/grumpyLab/grumpyLab-core/blob/main/docs/getting-started.md): which repositories to clone, the folder they go in, and the first checks. One command sets it up (below).
2. [Why grumpyLab exists](https://github.com/grumpyLab/grumpyLab-core/blob/main/docs/why.md): the problem, the choices, and what it asks of whoever runs it.
3. [The core's README](https://github.com/grumpyLab/grumpyLab-core#readme), then [the bootstrap order](https://github.com/grumpyLab/grumpyLab-core/blob/main/docs/bootstrap-order.md).
4. [The example configuration](https://github.com/grumpyLab/grumpyLab-config-public#readme), to try the core and to start your own.
5. [The journey](https://github.com/grumpyLab/grumpyLab-core/blob/main/docs/journey.md): how it got here, mistakes included.

```bash
curl -fsSL https://raw.githubusercontent.com/grumpyLab/grumpyLab-core/main/scripts/get-started | sh
```

It makes a `grumpyLab/` folder with the core and the example configuration side by side. [The guide](https://github.com/grumpyLab/grumpyLab-core/blob/main/docs/getting-started.md) shows how to read the script before running it, or to clone by hand.

## What is being worked on

The [public board](https://github.com/orgs/grumpyLab/projects/2/views/3) shows the tickets of the repositories below:

- [Goals](https://github.com/orgs/grumpyLab/projects/2/views/3): the milestones, with what is done and what is left
- [In progress](https://github.com/orgs/grumpyLab/projects/2/views/2): open tickets by status
- [Done](https://github.com/orgs/grumpyLab/projects/2/views/4): a selection of finished work, by area
- [Open work](https://github.com/orgs/grumpyLab/projects/2/views/1): every open ticket on the board

## Repositories

| Repository | What it is for |
|---|---|
| [grumpyLab-core](https://github.com/grumpyLab/grumpyLab-core) | The code any lab can use: Terraform modules, Ansible roles, the toolbox, the specifications, and the agents' rules |
| [grumpyLab-config-public](https://github.com/grumpyLab/grumpyLab-config-public) | An example configuration for the core. Every name, address, and key in it is invented |
| [grumpyLab-ansible-cert_get_put](https://github.com/grumpyLab/grumpyLab-ansible-cert_get_put) | An Ansible collection that gets TLS certificates with certbot and puts them on hosts |
| [grumpyLab-container-apt-cacher-ng](https://github.com/grumpyLab/grumpyLab-container-apt-cacher-ng) | A container image of apt-cacher-ng, so that many Linux machines fetch each package from the internet only once |

All are under the Apache License 2.0.

## Questions, contributions, and security

- **Contributing:** for now, only earlier contributors can open issues and pull requests or comment. You can still read, fork, and follow along. Each repository's `CONTRIBUTING.md`, such as [the core's](https://github.com/grumpyLab/grumpyLab-core/blob/main/CONTRIBUTING.md), says what helps and how.
- **Vulnerabilities:** report them privately, never in an issue. On the repository's **Security** tab, choose **Report a vulnerability**. [The core's SECURITY.md](https://github.com/grumpyLab/grumpyLab-core/blob/main/SECURITY.md) says what a useful report holds and what is in scope. Please don't test against any running system.
