# Docker CIS Benchmark Automation

Ansible playbooks that audit and remediate a Docker host against the **CIS Docker Benchmark v1.8.0**.

## Structure

```
Automation-main/
├── inventory/
│   ├── hosts                        # Target host(s)
│   └── group_vars/docker/vars.yml   # Group variables (syslog, etc.)
├── audit/                           # Read-only audit playbooks (sections 1–6)
├── Remediation/                     # Hardening playbooks (sections 1–5)
└── ansible.cfg
```

## Prerequisites

- Ansible >= 2.14
- Python 3 + `openpyxl` on the controller (`pip install openpyxl`)
- SSH access to the Docker host with `become: true` (sudo)
- Docker host: Ubuntu 22.04+ with Docker Engine installed

## Quick Start

### 1. Configure the inventory

Edit [`inventory/hosts`](inventory/hosts) and replace `192.168.1.8` with your Docker host IP or hostname.

Pre-accept the host key so SSH does not prompt:
```bash
ssh-keyscan <host> >> ~/.ssh/known_hosts
```

### 2. Run an audit

```bash
# Section 1 – Host configuration
ansible-playbook audit/auditSection1.yaml -i inventory/hosts

# All sections
for f in audit/audit*.y*ml; do ansible-playbook "$f" -i inventory/hosts; done
```

Reports are saved to `audit/docker_benchmark_reports/` as both JSON and Excel.

### 3. Apply remediation

> **Warning:** Always review playbooks before running in production. Backups of `/etc/docker/daemon.json` and `/etc/audit/rules.d/docker.rules` are automatically written to `/etc/docker/backups/` on the target host before any changes.

```bash
ansible-playbook Remediation/Remediation_Section1.yaml -i inventory/hosts
ansible-playbook Remediation/Remediation_Section2.yml  -i inventory/hosts
ansible-playbook Remediation/Remediation_Section4.yml  -i inventory/hosts
```

#### Prune images/containers (Section 6)

Image and container prune are **gated** by a safety variable to prevent accidental data loss:

```bash
ansible-playbook Remediation/Remediation_Section1.yaml -i inventory/hosts -e confirm_prune=true
```

### 4. Verify

Re-run the audit playbooks after remediation and compare the compliance score in the generated Excel report.

## Variables

| Variable | Default | Description |
|---|---|---|
| `syslog_host` | `127.0.0.1` | Syslog receiver for Docker log-driver (CIS 2.13) |
| `syslog_port` | `514` | Syslog UDP port |
| `confirm_prune` | `false` | Set `true` to enable `docker system prune` (CIS 6.1/6.2) |

Override with `-e var=value` or in `inventory/group_vars/docker/vars.yml`.

## Linting

```bash
pip install ansible-lint
ansible-lint audit/ Remediation/
```

## CIS Section Coverage

| Section | Audit | Remediation |
|---|---|---|
| 1 – Host Configuration | ✅ | ✅ |
| 2 – Docker Daemon | ✅ | ✅ |
| 3 – Docker Daemon Files | ✅ | ✅ (via Section 2 playbook) |
| 4 – Container Images | ✅ | ✅ (build-time items are manual) |
| 5 – Container Runtime | ✅ | ✅ |
| 6 – Security Operations | ✅ | ✅ (prune requires `confirm_prune=true`) |
