# KiwiPanel

![License](https://img.shields.io/badge/license-BSL-blue)
![Go Version](https://img.shields.io/badge/go-1.25+-00ADD8)
![Status](https://img.shields.io/badge/status-pre--alpha-red)
![Version](https://img.shields.io/badge/version-0.9.50-green)
[![Tests](https://github.com/kiwipanel/kiwipanel/actions/workflows/tests.yml/badge.svg)](https://github.com/kiwipanel/kiwipanel/actions/workflows/tests.yml)
[![Codacy Badge](https://app.codacy.com/project/badge/Grade/b1233420d6264734b6c79190bf03c354)](https://app.codacy.com/gh/kiwipanel/kiwipanel/dashboard?utm_source=gh&utm_medium=referral&utm_content=&utm_campaign=Badge_grade)
[![CircleCI](https://dl.circleci.com/status-badge/img/circleci/TdHcDLcKj4TGLSEydex7c4/KrDmj7ZSgx9CfqJDYaGqiU/tree/main.svg?style=svg&circle-token=CCIPRJ_Z5NjRKWznnW6hUrw8iWKk_72e33c3a3ad5ea0b1da43e617f5287a3cb19e53a)](https://dl.circleci.com/status-badge/redirect/circleci/TdHcDLcKj4TGLSEydex7c4/KrDmj7ZSgx9CfqJDYaGqiU/tree/main)

[![codecov](https://codecov.io/github/kiwipanel/kiwipanel/graph/badge.svg?token=LRQW6YYSOC)](https://codecov.io/github/kiwipanel/kiwipanel)

<p align="center">
  <img src="screenshot.png" alt="KiwiPanel Dashboard" width="600">
</p>

## KiwiPanel

⚠️ WARNING: PRE-ALPHA RELEASE - DO NOT DEPLOY TO PRODUCTION

KiwiPanel is a lightweight, source-available server control panel for managing a **LOMP stack**  
(Linux, OpenLiteSpeed, MariaDB, PHP).

It focuses on simplicity, transparency, and sane defaults — without bloat or lock-in.

### Where KiwiPanel stands (December 2026)

KiwiPanel has been in development for almost three years: from the first commit on
**13 January 2024** to today (**10 December 2026**), 1,062 days, with 1,158 commits. The latest release is **v0.9.50**; work since then (the
streamed server move, imports from other panels) is on `main`. Features are covered by tests
and, almost all of them, tried on real servers (Ubuntu 22.04/24.04/26.04, Debian 12,
AlmaLinux 9/10) before they are called done. It is still pre-alpha: the database schema can
change between releases, and such a change means reinstalling.

### Key Features

**Websites**
- **Website management** - Create and delete websites on OpenLiteSpeed, with three site types: PHP, Reverse Proxy (whole site) and Static; domains and aliases are set when the website is created
- **Website creation wizard** - A Linux user per website, a client home per owner, optional database, optional WordPress, auto-generated client credentials; validated before anything is written, removed whole if a step fails
- **Isolation** - Each website's folder is closed to every other website and client (`0710`, checked and repaired daily); `open_basedir` and `disable_functions` on by default; PHP's applied settings verified by asking PHP itself
- **Recently deleted** - A deleted website waits (14 days by default) with its files, databases and certificate, and can be restored in one click
- **Reverse proxy** - Whole-site proxy or per-path rules, with SSRF and DNS-rebinding protection, WebSockets, health checks
- **Rewrite rules & .htaccess** - Rewrite rule management, `.htaccess` compatibility checker and converter, and automatic OpenLiteSpeed reload when a `.htaccess` changes
- **SSL/TLS** - Let's Encrypt with auto-renewal, custom certificate upload, Force HTTPS
- **Panel address** - Give the panel its own domain with a Let's Encrypt certificate; `https://<ip>:8443` always stays as the way in
- **HTTP auth** - Password-protected folders, never cached by a shared cache (Cloudflare)
- **File manager** - Ace Editor, resumable uploads (tus), compress/extract, permissions, search, trash; every action runs through `os.Root`, so a website user cannot redirect the root agent with a link
- **Terminal** - Per-website sandboxed terminal (5 layers: systemd sandbox, the website's own Linux user, command guard, restricted PATH, rcfile), idle timeout, an on/off switch, and recorded sessions an administrator can review and download
- **PHP** - PHP 8.3–8.5 installed by default, chosen per site, with per-site settings; global security presets that keep WordPress working; per version a php.ini editor, extensions, LSAPI worker limits, phpinfo and logs; an optional switch letting owners add their own php.ini directives; manual lsphp updates through package protection
- **Cron jobs** (new, December 2026; not yet drilled on every distribution) - Scheduled jobs per website, run as the website's own Linux user in a systemd timer and sandbox, never as root: WordPress cron and Laravel scheduler presets, or a custom command; a time limit, no overlapping runs, Run now, results and output, alerts when a job keeps failing. Jobs pause with the website (Recently deleted, owner suspended) and come back switched off after a restore or a move. Administrators see every website's jobs on one page, with Pause all and Resume all

**WordPress**
- **One-click WordPress install** - From the wizard or a website's Apps tab, checksummed download, run as the website's user in a sandbox
- **WordPress Toolkit** - Every WordPress site on the server in one list; core, plugin and theme updates with a backup first and an automatic restore when the update fails; file checksum verification; one-time admin login; security hardening rules; debug and auto-update settings; changing the site's address to the website's domain
- **Staging copies** - Clone a site to a password-protected staging copy, and refresh it from production

**Databases**
- **MariaDB management** - Server-level administration plus a database tab per website (create, delete, users)
- **Database backups and restores** - Manual and scheduled dumps, restore into a website's database with a safety copy and Undo, import of large `.sql`/`.sql.gz` files (the limit follows the longest-restore setting and the server's measured speed)

**Backups**
- **Website backups** - Full or files-only, zstd archives, read as the website's user, differential backups (a full every N), free-space checks before anything is written, schedules, a server backup policy for owners
- **Restore center** - One page to restore files and databases from here or from an off-server place, with a check before anything changes and Undo of a files restore
- **Off-server copies** - Up to three places at once: S3-compatible storage (AWS, Cloudflare R2, Backblaze B2, Wasabi and more), SFTP, Dropbox, pCloud, Koofr. Encrypted with age to a backup decryption key the server never stores, read back and verified, with retention per place
- **KiwiPanel's own state** - Daily copies of the panel itself, restorable with `kiwipanel panel restore` or the `kiwi` bash tool even when the panel cannot start

**Migration**
- **Import a website** - Bring one website from another KiwiPanel's backups
- **Move a server here** - Bring a whole KiwiPanel server (owners, plans, websites, databases, certificates, schedules) from its off-server copies, or directly server to server over SSH without any storage in between, streamed so the old server needs little free disk
- **From another panel** - Connect to an old server over SSH and import its websites from aaPanel, CloudPanel, CyberPanel, FastPanel, HestiaCP, Virtualmin (Apache or nginx, sub-servers and alias servers included), WPTangToc OLS, or a server with nginx or Apache set up by hand; each import is checked against the old site before it opens, with a report of what is left to do; the old server's cron jobs are listed on the website as suggestions, each added with one click
- **Move this server away** - Prepare a server for moving: puts WordPress sites in maintenance, takes a fresh backup of every site, proves every copy at the place

**Users, plans and limits**
- **Users and roles** - Root administrator, administrators, clients, read-only demo accounts; each client has its own Linux account and home
- **Plans** - Limits for websites, domains, databases, disk and cron jobs (presets and custom commands allowed, most jobs per website, shortest interval); refusals that name the plan and its numbers
- **Disk limits** - Files and databases measured per client; once "Enforce disk limits" is turned on, checked before every large write; optional hard limits through Linux group quotas

**Server and security**
- **Dashboard and health** - Live metrics and history charts, service control, a health report with 40+ checks, public status endpoint with support tokens
- **Watchdog** - Restarts OpenLiteSpeed, MariaDB and Redis (when installed) after a crash, even when systemd gave up
- **Updates** - Signed, checksummed self-update of panel and agent with database backup and rollback; OpenLiteSpeed updates with website checks and rollback; system updates
- **Rescue token** - Root-level changes need a token only the server owner holds: root's SSH keys, SSH settings, the firewall switch, and the rescue terminal and rescue file manager (root's own terminal and file manager inside the panel)
- **SSH and firewall** - Root's SSH keys read from what sshd really uses, port and password settings with 30-second auto-rollback, UFW/firewalld rules, Fail2ban
- **Activity log** - Who did what in the panel, server-wide and per website; clients see their own, without administrators' addresses
- **Passcode gate** - The panel answers only at `https://<ip>:8443/<passcode>`; change the passcode with `kiwipanel passcode`
- **System tools** - Hostname, timezone, locale, swap, processes, open ports, disk usage, scheduled reboot, NTP, DNS resolvers, sysctl presets, journal size, out-of-memory history, the server's own cron jobs (read-only), audit log from the journal
- **Privilege separation** - The web panel runs unprivileged; a root agent does host work only through a validated local API
- **CLI** - `kiwipanel` for checks, diagnostics, hardening, repairs (`repair vhosts`, `repair linux-users`, `repair lsws`), backups, restore, migration, password reset, turning the panel off and on (`maintain lock|unlock`) and hiding the server's default page behind a decoy (`mask`); `kiwi` (bash) for rescue when nothing else runs

### Built for Developers & VPS Users

- Developers who want full control and visibility
- VPS users who prefer lightweight tools
- Sysadmins who value clean configs and reproducibility

### Early Development Notice

This project is still in **early development** and evolving rapidly. APIs, features, and internal design may change at any time.

- Expect breaking changes
- Expect missing features
- Expect rough edges

Feedback, issue reports, and contributions are welcome and encouraged. KiwiPanel is built in the open, with the goal of growing into a dependable, no-nonsense control panel that respects both the server and the user.

### Supported Operating Systems

KiwiPanel supports non-EOL Linux distributions with **systemd 249+**, officially supported by OpenLiteSpeed.

- Debian 12, 13
- Ubuntu LTS 22.04, 24.04, 26.04
- Rocky Linux 9, 10
- AlmaLinux 9, 10
- RHEL 9 and compatible derivatives

> **Note:** Debian 11, AlmaLinux 8, Rocky Linux 8, and RHEL 8 are **not supported** — they ship with systemd < 249 which lacks required security features for terminal sandboxing.

CentOS Stream and EOL distributions are not supported.

## KiwiPanel Installation

### Prerequisites

- Fresh VPS with supported OS (systemd 249+ required)
- Minimum 512MB RAM with swap, which the installer creates (1GB is recommended); an LXC or OpenVZ container without swap needs 1GB
- Minimum 1GB disk space
- Root access

### Install

The installer is intentionally limited to a **fresh VPS** or resuming an
installer-owned interrupted installation. Do not rerun it to update or reinstall
an existing KiwiPanel host: it detects durable installation evidence and exits
before downloading, extracting, replacing binaries, changing metadata, or
stopping services.

For an installed host, check for a release with:

```bash
kiwipanel panel update
```

Review and apply an available release from **Updates → KiwiPanel Updates**.

**Option 1:**
```bash
bash <(curl -fsSL https://raw.githubusercontent.com/kiwipanel/install/main/install)
```

**Option 2:**
```bash
curl -sLO https://raw.githubusercontent.com/kiwipanel/install/main/install && chmod +x install && sudo bash install
```

### Installer verification and selected steps

Using a previously downloaded [installer](install), run `sudo bash install --verify-only`
(or append `--verify-only` to the bootstrap invocation above). Verification can run
on fresh, interrupted, or installed hosts. It does not download anything, source
release helpers, create logs or locks, change markers, repair files, or initiate
service actions. Downloading the bootstrap itself is separate from verification.

##### Port 8443:
On some cloud service providers such as Amazon Lightsail or Oracle, you have to manually open the port 8443 inside their control dashboards.

## Roadmap

The roadmap below reflects the current direction, with progress status based on actual code implementation. Priorities may shift based on real-world usage and community feedback.

### Phase 0 — Foundation (Pre-Alpha) ✅ COMPLETE
**Goal:** Establish a clean, inspectable core with minimal abstraction.

- [x] Installer bootstrap for supported Linux distributions
- [x] Go-based modular backend architecture with clean separation of concerns
- [x] CLI framework (`kiwipanel`) with comprehensive system-level operations
- [x] SQLite-based local state with SQLC for type-safe operations
- [x] Thorough system inspection (CPU, memory, disk, OS...) with `kiwipanel check`
- [x] OpenLiteSpeed + MariaDB + PHP stack provisioning
- [x] Clear separation between panel logic and system tooling
- [x] Internal logging and structured error handling
- [x] Kernel hardening via `kiwipanel harden kernel` with {check, apply, rollback}
- [x] Agent system for privileged operations with proper isolation

---

### Phase 1 — Core Panel Features (Alpha) ✅ COMPLETE
**Goal:** Make KiwiPanel usable for real servers with limited scope.

- [x] Rescuing and diagnosing tool (`kiwi` command line using bash)
- [x] Web-based self-update functionality
- [x] Web UI authentication with session management and role-based access control
- [x] Live dashboard with real-time VPS performance metrics
- [x] Agent system for privileged operations with separate binary
- [x] Service management (start/stop/reload)
  - OpenLiteSpeed
  - MariaDB
  - PHP
- [x] User management with isolated accounts, permissions, levels, and roles
  - Auto-generated credentials for new client users (crypto/rand, 16+ char passwords)
  - Client home directory creation with per-user UID (10000+)
  - PAM limits enforcement per user
  - System user verification (DB↔OS sync with orphan detection)
- [x] Comprehensive log viewer (OLS, MariaDB, system, website access/error logs with statistics)
- [x] Full website management:
  - Three site types: PHP, Reverse Proxy, Static (immutable at creation time)
  - Virtual host creation with an auto-generated Linux user per website (`{owner prefix}_{domain}`)
  - Client home directory + UID/GID collision resilience (agent retry + panel DB sync)
  - Confirmation page with directory structure preview
  - Document root configuration
  - PHP version selection (8.3, 8.4, 8.5 installed by default)
  - Domains and aliases at creation
  - Site-type guards (defense-in-depth: incompatible features return 404)
  - Website permission verification with fix commands
- [x] Database management (create/delete users & databases)
- [x] File manager with Ace Editor, upload (tus protocol), download, compress/decompress, chmod, search, trash
- [x] Safe defaults for permissions and filesystem layout with per-website Linux users
- [x] Non-destructive config generation (no silent overwrites)
- [x] Per-website sandboxed terminal with systemd sandbox and Linux user isolation
- [x] PHP version per site with suEXEC + lsphp pools
- [x] SSL/TLS management:
  - Free Let's Encrypt certificates (automated issuance + renewal)
  - Custom certificate upload
  - Certificate removal and renewal
  - Force HTTPS toggle
  - OLS virtual host SSL configuration
- [x] Plans with enforced limits (websites, domains, databases, disk, cron jobs) and switches (rewrite rules, reverse proxy, app install, cron presets, custom cron commands)
- [x] Demo mode (read-only admin account for showcasing)

---

### Phase 2 — Security & Hardening ✅ COMPLETE
**Goal:** Secure-by-default without hiding the system.

- [x] Security audit via `kiwipanel check` and the health report
- [x] Firewall management (UFW / firewalld) with preview and auto-rollback
- [x] Website terminal sandbox (systemd transient service, UID isolation, command guard, PATH restriction, rcfile, PAM limits)
- [x] Website settings: HTTP auth, rewrite rules, PHP, SSL, danger zone (the security, static content, limits, index files and redirects tabs save their values but do not apply them yet: see Phase 5)
- [x] PHP security: `open_basedir`, `disable_functions` presets, global hardening, audit trail
- [x] Fail2ban integration
- [x] SSH hardening (port, password login, root's keys) with rollback timer
- [x] System settings and tools (hostname, timezone, swap, updates, processes, ports, disk, reboot, NTP, DNS, sysctl, cron viewer, audit log)

---

### Phase 3 — Core Reliability & Operations ✅ COMPLETE
**Goal:** Make KiwiPanel trustworthy with automated recovery, consistent backups and resource limits.

- [x] Idempotent installer with resume support, verification and readiness check
- [x] Embedded, checksummed SQLite schema with fail-closed startup
- [x] Signed release manifests; panel and agent updated together with database backup and rollback
- [x] Update trust boundary: root-only staging, root-owned binaries, verified after apply
- [x] Self-healing services and a watchdog that also heals units systemd gave up on
- [x] Website isolation (`0710` website folders, repaired daily)
- [x] Website ↔ database relationship, created with the website, removed with it
- [x] MariaDB management, database backups, restore with safety copy and Undo, large imports
- [x] Website backups: full and files-only, differential, schedules, server policy
- [x] Free-space and inode checks before every large write
- [x] Restore center with Undo
- [x] Backups of KiwiPanel itself, restorable from the CLI and from bash
- [x] Disk limits per client, with optional kernel group quotas
- [x] OpenLiteSpeed updates with website checks and rollback
- [x] Panel on its own domain with Let's Encrypt
- [x] Rescue token for root-level changes
- [x] Recently deleted websites

---

### Phase 4 — Backups off the server, apps and migration 🟡 MOSTLY DONE
**Goal:** Keep data safe off the server, run WordPress well, and make moving to KiwiPanel easy.

- [x] Off-server copies to up to three places (S3-compatible, SFTP, Dropbox, pCloud, Koofr), age-encrypted, verified, with retention
- [x] One-click WordPress install
- [x] Website cron jobs, run as the website's user (built; cross-distribution drill to come)
- [x] Imports from other panels name the old server's cron jobs
- [x] WordPress Toolkit (updates with automatic restore, verification, one-time login, hardening, address change)
- [x] WordPress staging copies with refresh from production
- [x] Import one website from another KiwiPanel
- [x] Move a whole KiwiPanel server, through a backup place or directly over SSH (streamed)
- [x] Import from aaPanel, CloudPanel, CyberPanel, FastPanel, HestiaCP, Virtualmin, WPTangToc OLS and servers set up by hand (nginx or Apache)
- [ ] cPanel and DirectAdmin import, then Plesk
- [ ] Push a staging copy back to production
- [ ] An attached disk as a backup place

---

### Phase 5 — Hardening & Operations ⬜ PLANNED
**Goal:** Fewer surprises for whoever runs the server.

- [ ] Schema freeze before the first release that keeps users' data (from then on, upgrades by migration instead of reinstall)
- [ ] Suspending a website takes it offline (today the switch only marks it as suspended)
- [ ] Apply the website settings that are saved but not applied yet (directory listing, gzip, limits, index files, redirects, hotlink protection)
- [ ] Alerts by email and webhooks (Slack, Discord)
- [ ] Two-factor authentication
- [ ] A weekly fresh-install and update drill on every supported distribution
- [ ] Test that backups really restore, not only that their bytes match
- [ ] Protect the off-server storage account from a hacked server
- [ ] Fail2ban for the panel and websites, not only SSH
- [ ] Warn about vulnerable WordPress plugins and themes
- [ ] A first-run checklist and one "Needs attention" page for the whole server
- [ ] Install and remove PHP versions and extensions from Settings → Applications
- [ ] Strictly typed agent protocol for every route
- [ ] SELinux policy (KiwiPanel sets SELinux to Permissive today) and AppArmor
- [ ] Config drift detection
- [ ] WAF for hosted sites, malware scanning

---

### Phase 6 — Ecosystem ⬜ PLANNED
**Goal:** Features that grow the ecosystem.

- [ ] DNS zones and email hosting
- [ ] More one-click apps (Laravel, Node.js)
- [ ] JSON API with an OpenAPI spec
- [ ] Prometheus-compatible metrics
- [ ] Performance tuning presets (OPcache, MariaDB)
- [ ] Per-site traffic accounting
- [ ] phpMyAdmin per database
- [ ] Per-account CPU and memory limits

---

### Phase 7 — KiwiPanel Cloud ⬜ PLANNED
**Goal:** Services around the panel, and the commercial license.

- [ ] cloud.kiwipanel.com
- [ ] Offline license file for the commercial license
- [ ] KiwiPanel Cloud backups: off-server storage a hacked server cannot delete

---

### 🤝 Contributing
We welcome contributions! However, because KiwiPanel uses a dual-licensing model (Community & Commercial), we need to ensure we have the legal right to include your code in both versions.

By submitting a Pull Request, you agree that:
1.  You own the rights to the code you are contributing.
2.  You grant the project owner (Vuong Nguyen) an unrestricted, perpetual right to use, modify, and distribute your contribution as part of KiwiPanel (including in the Commercial License version).

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full Contributor License Agreement (CLA).

## License Summary

KiwiPanel is **source-available** software released under a **Business Source License (BSL-style)**.

### ✅ Free to use if you are:
- An individual (personal, educational, or hobby use)
- A non-profit organization
- A business with **less than $100,000 USD in annual revenue**

### ❌ You may NOT:
- Redistribute or resell the software
- Offer KiwiPanel as a hosted or managed service (SaaS / PaaS)
- Create or distribute forks
- Relicense the code under GPL, AGPL, or any other open-source license

### 💼 Commercial Use
If your organization exceeds the free-use limits, a **commercial license is required**.

📄 See the full [LICENSE](./LICENSE.md) for details.
