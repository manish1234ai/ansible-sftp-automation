# Automated Hardened SFTP & SSH Key Deployment (RHEL 9)

An idempotent Ansible project that provisions a chroot-isolated SFTP server and dynamically manages multi-node Ed25519 SSH key authentication across RHEL 9 hosts.

## Features
- **Hardened SFTP Subsystem:** Configures `internal-sftp` with `ChrootDirectory`, `/sbin/nologin` shells, and key-only authentication.
- **Dynamic Key Lifecycle:** Generates Ed25519 key pairs on client nodes (`node1`, `node2`), captures public keys via Ansible facts (`hostvars`), and deploys them to the central SFTP server.
- **Zero Hardcoded Secrets:** Dynamically harvests keys at runtime without storing credentials in version control.

## Usage
```bash
ansible-galaxy collection install ansible.posix
ansible-playbook -i inventory.ini playbook/sftp-keybase.yml
```
