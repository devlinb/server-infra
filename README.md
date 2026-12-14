# server-infra (`generativestorytelling.ai`)

Declarative **Ansible + native Linux + SOPS/`age`** infrastructure for `www.generativestorytelling.ai`.
Safe to publish as a public/open-source Git repository: all secret values in `secrets/*.sops.yml` are encrypted with [`age`](https://github.com/FiloSottile/age) via [SOPS](https://github.com/getsops/sops).

## What's Managed
- **`base`**: Non-root `deploy` user (scoped sudo for `systemctl restart <app>`), SSH hardening, UFW firewall, `fail2ban`, `goaccess` crons (live every 10m, historical hourly with `--ignore-crawlers`), `restic`.
- **`redis`**: Native `apt` `redis-stack-server` bound to `127.0.0.1:6379` with AOF persistence in `/etc/redis/data`.
- **`prosody`**: XMPP server (`generativestorytelling.ai`, `conference.*`, `share.*`) with syslog set to `warn` (fixing debug syslog bloat).
- **`apps`**: Decrypts `secrets/apps.sops.yml` on the control node, writes `/etc/apps/<app>.env` (`chmod 600`, root-only, outside `/var/www`), and manages native `systemd` units per Node.js app running as `deploy`.
- **`nginx`**: Reverse proxy for all 5 domains + `snippets/deny-dotfiles.conf` + direct backend directory lockdown + GoAccess at `/goaccess/`.

## Prerequisites (Control Machine)
- `sops` and `age` in `$PATH` (`~/.local/bin`)
- Your `age` private key at `~/.config/sops/age/keys.txt` (**back this up in your password manager — never commit it!**)
- Ansible venv:
  ```bash
  python3 -m venv .venv
  .venv/bin/pip install ansible-core
  .venv/bin/ansible-galaxy collection install -r requirements.yml
  ```

## Common Operations

### 1. Dry-run changes before applying
```bash
PATH="$HOME/.local/bin:$PATH" .venv/bin/ansible-playbook site.yml --check --diff
```

### 2. Apply configuration to production
```bash
PATH="$HOME/.local/bin:$PATH" .venv/bin/ansible-playbook site.yml
```

### 3. Edit secrets (SOPS + `age`)
```bash
PATH="$HOME/.local/bin:$PATH" sops secrets/apps.sops.yml
```
SOPS decrypts into your `$EDITOR` and re-encrypts automatically on save. Then push updated env files to the server:
```bash
PATH="$HOME/.local/bin:$PATH" .venv/bin/ansible-playbook site.yml --tags apps
```

### 4. One-time cutover from legacy PM2 + Docker Redis + snapd
```bash
PATH="$HOME/.local/bin:$PATH" .venv/bin/ansible-playbook migrate-from-legacy.yml
PATH="$HOME/.local/bin:$PATH" .venv/bin/ansible-playbook site.yml
```

### 5. Migrating to a Brand-New VPS
1. Provision a fresh Ubuntu 22.04/24.04 VPS and update `ansible_host` in `inventory/hosts.yml`.
2. Restore `/etc/redis/data` and `/var/lib/prosody` (plus `/etc/letsencrypt` or re-run `certbot`) from your off-box backup.
3. Run `ansible-playbook site.yml`.
4. Deploy your app builds via GitHub Actions (see `docs/github-actions-deploy.yml`) and update DNS.
