# HomeSecExplorer Ansible Roles

This is the **official index** of Ansible roles maintained by **HomeSecExplorer**.

- [Ansible Galaxy](https://galaxy.ansible.com/ui/standalone/namespaces/23042/)

---

## Roles

- [pihole](https://github.com/HomeSecExplorer/ansible-role-pihole)
- [sshaudit](https://github.com/HomeSecExplorer/ansible-role-sshaudit)
- [autoupdate](https://github.com/HomeSecExplorer/ansible-role-autoupdate)
- [gitlab](https://github.com/HomeSecExplorer/ansible-role-gitlab)

### Archived Roles

- [cloudflared](#cloudflared)

---

### pihole

[![CI](https://github.com/HomeSecExplorer/ansible-role-pihole/actions/workflows/ci.yml/badge.svg)](https://github.com/HomeSecExplorer/ansible-role-pihole/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/HomeSecExplorer/ansible-role-pihole)](https://github.com/HomeSecExplorer/ansible-role-pihole/releases)
[![Galaxy downloads](https://img.shields.io/ansible/role/d/HomeSecExplorer/pihole?label=Galaxy%20downloads)](https://galaxy.ansible.com/ui/standalone/roles/HomeSecExplorer/pihole/)
[![Stars](https://img.shields.io/github/stars/HomeSecExplorer/ansible-role-pihole)](https://github.com/HomeSecExplorer/ansible-role-pihole/stargazers)
[![Issues](https://img.shields.io/github/issues/HomeSecExplorer/ansible-role-pihole)](https://github.com/HomeSecExplorer/ansible-role-pihole/issues)
[![PRs](https://img.shields.io/github/issues-pr/HomeSecExplorer/ansible-role-pihole)](https://github.com/HomeSecExplorer/ansible-role-pihole/pulls)

**What it does**

- Installs, configures, and manages **Pi-hole v6.x**.
- Full lifecycle setup (service, config, and common homelab defaults).

**Links**

- [GitHub](https://github.com/HomeSecExplorer/ansible-role-pihole)
- [Galaxy](https://galaxy.ansible.com/ui/standalone/roles/HomeSecExplorer/pihole/)

---

### sshaudit

[![CI](https://github.com/HomeSecExplorer/ansible-role-sshaudit/actions/workflows/ci.yml/badge.svg)](https://github.com/HomeSecExplorer/ansible-role-sshaudit/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/HomeSecExplorer/ansible-role-sshaudit)](https://github.com/HomeSecExplorer/ansible-role-sshaudit/releases)
[![Galaxy downloads](https://img.shields.io/ansible/role/d/HomeSecExplorer/sshaudit?label=Galaxy%20downloads)](https://galaxy.ansible.com/ui/standalone/roles/HomeSecExplorer/sshaudit/)
[![Stars](https://img.shields.io/github/stars/HomeSecExplorer/ansible-role-sshaudit)](https://github.com/HomeSecExplorer/ansible-role-sshaudit/stargazers)
[![Issues](https://img.shields.io/github/issues/HomeSecExplorer/ansible-role-sshaudit)](https://github.com/HomeSecExplorer/ansible-role-sshaudit/issues)
[![PRs](https://img.shields.io/github/issues-pr/HomeSecExplorer/ansible-role-sshaudit)](https://github.com/HomeSecExplorer/ansible-role-sshaudit/pulls)

**What it does**

- Hardens SSH server and client configurations based on [ssh-audit](https://github.com/jtesta/ssh-audit) recommendations.
- Applies distribution-specific hardening profiles and cryptographic settings.
- Supports host key management and optional SSH connection rate throttling where available.

**Links**

- [GitHub](https://github.com/HomeSecExplorer/ansible-role-sshaudit)
- [Galaxy](https://galaxy.ansible.com/ui/standalone/roles/HomeSecExplorer/sshaudit/)

---

### autoupdate

[![CI](https://github.com/HomeSecExplorer/ansible-role-autoupdate/actions/workflows/ci.yml/badge.svg)](https://github.com/HomeSecExplorer/ansible-role-autoupdate/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/HomeSecExplorer/ansible-role-autoupdate)](https://github.com/HomeSecExplorer/ansible-role-autoupdate/releases)
[![Galaxy downloads](https://img.shields.io/ansible/role/d/HomeSecExplorer/autoupdate?label=Galaxy%20downloads)](https://galaxy.ansible.com/ui/standalone/roles/HomeSecExplorer/autoupdate/)
[![Stars](https://img.shields.io/github/stars/HomeSecExplorer/ansible-role-autoupdate)](https://github.com/HomeSecExplorer/ansible-role-autoupdate/stargazers)
[![Issues](https://img.shields.io/github/issues/HomeSecExplorer/ansible-role-autoupdate)](https://github.com/HomeSecExplorer/ansible-role-autoupdate/issues)
[![PRs](https://img.shields.io/github/issues-pr/HomeSecExplorer/ansible-role-autoupdate)](https://github.com/HomeSecExplorer/ansible-role-autoupdate/pulls)

**What it does**

- Installs and configures automatic package updates.
  - Debian and Ubuntu use `unattended-upgrades`.
  - Rocky Linux uses `dnf-automatic`.
- Supports configurable update schedules, reboot behavior, and notifications.

**Links**

- [GitHub](https://github.com/HomeSecExplorer/ansible-role-autoupdate)
- [Galaxy](https://galaxy.ansible.com/ui/standalone/roles/HomeSecExplorer/autoupdate/)

---

### gitlab

[![CI](https://github.com/HomeSecExplorer/ansible-role-gitlab/actions/workflows/ci.yml/badge.svg)](https://github.com/HomeSecExplorer/ansible-role-gitlab/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/HomeSecExplorer/ansible-role-gitlab)](https://github.com/HomeSecExplorer/ansible-role-gitlab/releases)
[![Galaxy downloads](https://img.shields.io/ansible/role/d/HomeSecExplorer/gitlab?label=Galaxy%20downloads)](https://galaxy.ansible.com/ui/standalone/roles/HomeSecExplorer/gitlab/)
[![Stars](https://img.shields.io/github/stars/HomeSecExplorer/ansible-role-gitlab)](https://github.com/HomeSecExplorer/ansible-role-gitlab/stargazers)
[![Issues](https://img.shields.io/github/issues/HomeSecExplorer/ansible-role-gitlab)](https://github.com/HomeSecExplorer/ansible-role-gitlab/issues)
[![PRs](https://img.shields.io/github/issues-pr/HomeSecExplorer/ansible-role-gitlab)](https://github.com/HomeSecExplorer/ansible-role-gitlab/pulls)

**What it does**

- Installs and configures **GitLab** using the official Omnibus packages.
- Manages GitLab configuration (`gitlab.rb`) and optional self-signed certificates.
- Automatically applies configuration changes and retries failed reconfigurations on subsequent runs.

**Links**

- [GitHub](https://github.com/HomeSecExplorer/ansible-role-gitlab)
- [Galaxy](https://galaxy.ansible.com/ui/standalone/roles/HomeSecExplorer/gitlab/)

---

### cloudflared

![Status](https://img.shields.io/badge/status-archived-red)
[![Release](https://img.shields.io/github/v/release/HomeSecExplorer/ansible-role-cloudflared)](https://github.com/HomeSecExplorer/ansible-role-cloudflared/releases)

> [!WARNING]
> This role is archived and no longer maintained.
>
> Cloudflare removed the `proxy-dns` command in cloudflared
> version `2026.2.0`, which this role depends on.
>
> The final release pins cloudflared to `2026.1.2` to allow
> existing installations to migrate to an alternative solution.
> New deployments are discouraged.
>
> [Official Cloudflare announcement](https://developers.cloudflare.com/changelog/post/2025-11-11-cloudflared-proxy-dns/)

**What it does**

- Installs and configures **cloudflared** as a DNS-over-HTTPS (DoH) proxy.
- Supports multiple instances with individual listening ports and upstream resolvers.

**Links**

- [GitHub](https://github.com/HomeSecExplorer/ansible-role-cloudflared)
- [Galaxy](https://galaxy.ansible.com/ui/standalone/roles/HomeSecExplorer/cloudflared/)

---
