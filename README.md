# Proxmox Ansible Bootstrap

## Usage

1. Fill your variables in `group_vars/proxmox.yml` (Robot credentials, partitioning, network, SSH key, etc).
2. Optionally: for per-host config, create `host_vars/<main_ip>.yml`.
3. Adjust `inventory` with your correct main_ip.

## Workflow

- The playbook runs **entirely from Ansible**:
    - Triggers the Hetzner OS install (installimage) via API
    - Waits for SSH to be ready
    - Runs the Proxmox/bootstrap tasks on the new server (install, network, user, mail, etc.)

## Run

```bash
ansible-playbook -i inventory playbook.yml
```

## Note

- Playbook is yamllint clean.
- All secrets/credentials/partitioning are handled via vars.
- Supports Proxmox subscription warning removal and full mail relay config.
