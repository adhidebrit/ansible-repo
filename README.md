# Ansible Hands-on Collection (`adhideb.handson`)

A practice project to learn Ansible automation: how to organise code as a
collection, install it from GitHub and run it on a server or a container.

## What this project does

| Environment | Playbook | Role | Result |
|---|---|---|---|
| AWS EC2 (Amazon Linux 2023) | `playbooks/site.yml` | `nginx_setup` | Installs nginx, publishes a web page, starts the service |
| Docker (Debian container) | `playbooks/docker.yml` | `tools_setup` | Installs `jq` and `tree`, creates a text report |

## Project structure

```
ansible-repo/
├── galaxy.yml              # Collection name and version
├── meta/runtime.yml        # Minimum Ansible version
├── playbooks/              # Which role to run, and where
├── roles/
│   ├── nginx_setup/
│   └── tools_setup/
├── Dockerfile              # Builds the Ansible image
└── docker-compose.yml      # Runs the container
```

## Concepts used

- **Playbook:** selects the hosts and the roles.
- **Role:** a reusable unit for one job.
- **Tasks:** steps that run from top

To execute the ansible repo as collection run these
ansible-galaxy collection install /work --force
ansible-playbook adhideb.handson.h_a_docker

After executing to test run these cmds
jq --version           # prints a version, such as jq-1.7
tree --version         # prints the tree version
cat /tmp/report.txt    # template and variables
cat /tmp/changes.log   # one timestamp each time the handler ran