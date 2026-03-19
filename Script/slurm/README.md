# Slurm Cluster Tools

CLI tools for Slurm HPC cluster management. These require Slurm to be
installed; on non-Slurm servers they exit silently.

## User Tools

| Command | Description |
|---------|-------------|
| `myjobs` | View your active and recently completed jobs |
| `cluster-status` | Cluster-wide overview: nodes, GPUs, queue, partitions |
| `gpu-free` | Per-node GPU availability with VRAM details |
| `whogpu` | Who is using which GPUs, grouped by node |
| `jobstats <jobid>` | Detailed stats for a completed or running job |
| `mage-rank [user]` | View or change priority ranks (admin: `mage-rank user rank`) |

## Admin Tools

| Command | Description |
|---------|-------------|
| `create-user <name> <role>` | Register a new user across the entire cluster |
| `remove-user [--keep-files] <name>` | Remove a user from all cluster nodes |

## Background Services

| File | Description |
|------|-------------|
| `gpu-vram-collector` | Cron job: caches per-GPU VRAM from all nodes (for `gpu-free`) |
| `cluster-motd` | Dynamic MOTD: cluster status shown at SSH login |

## Configuration

| File | Deployed To | Description |
|------|-------------|-------------|
| `conf/mage-rank.conf` | `/etc/slurm/mage-rank.conf` | Priority rank display names |
| `templates/preemptable-train.sbatch.template` | `/usr/local/share/slurm-templates/` | Reusable preemptable job template |

## For IT Members

The Ansible infrastructure project managing the cluster lives at
`/opt/slurm-cluster/`. It contains:

```
/opt/slurm-cluster/
├── ansible.cfg              # Ansible configuration
├── inventories/             # Node definitions, user accounts (vault-encrypted)
├── templates/               # Jinja2 templates (slurm.conf, gres.conf, etc.)
├── playbooks/               # Operational playbooks
│   ├── site.yml             #   Full cluster deployment
│   ├── compute-node-add.yml #   Onboard a new compute node
│   ├── slurm-config-update.yml  # Push config changes to all nodes
│   ├── user-add.yml         #   Provision user (called by create-user)
│   └── user-remove.yml      #   Offboard user (called by remove-user)
├── roles/                   # Ansible roles (slurm, monitoring, ssh, backup, etc.)
└── docs/                    # Detailed admin docs, user guide, priority system
```

Common admin operations:

```bash
cd /opt/slurm-cluster

# Add a new compute node
ansible-playbook playbooks/compute-node-add.yml -e "target=<hostname>"

# Push Slurm config changes to all nodes
ansible-playbook playbooks/slurm-config-update.yml

# Full cluster deployment (all roles)
ansible-playbook playbooks/site.yml

# View encrypted inventory
ansible-vault view inventories/group_vars/login_vault.yml
```

See `/opt/slurm-cluster/docs/` for detailed documentation.
