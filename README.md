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

KiwiPanel is a lightweight, open-source server control panel for managing a **LOMP stack**  
(Linux, OpenLiteSpeed, MariaDB, PHP).

It focuses on simplicity, transparency, and sane defaults — without bloat or lock-in.

### Where KiwiPanel stands (December 2026)

KiwiPanel has been in development for almost three years: from the first commit on
**13 January 2024** to today (**9 December 2026**), 1,061 days, with 1,158 commits made on
250 of those days. The latest release is **v0.9.50**; work since then (the
streamed server move, imports from other panels) is on `main`. Features are covered by tests
and, almost all of them, tried on real servers (Ubuntu 22.04/24.04/26.04, Debian 12,
AlmaLinux 9/10) before they are called done. It is still pre-alpha: the database schema can
change between releases, and such a change means reinstalling.

### Key Features

**Websites**
- **Website management** - Full vhost lifecycle (create, suspend, activate, delete) on OpenLiteSpeed, with three site types: PHP, Reverse Proxy (whole site) and Static
- **Website creation wizard** - A Linux user per website, a client home per owner, optional database, optional WordPress, auto-generated client credentials; validated before anything is written, removed whole if a step fails
- **Isolation** - Each website's folder is closed to every other website and client (`0710`, checked and repaired daily); `open_basedir` and `disable_functions` on by default; PHP's applied settings verified by asking PHP itself
- **Recently deleted** - A deleted website waits (14 days by default) with its files, databases and certificate, and can be restored in one click
- **Reverse proxy** - Whole-site proxy or per-path rules, with SSRF and DNS-rebinding protection, WebSockets, health checks
- **Rewrite rules & .htaccess** - Rewrite rule management, `.htaccess` compatibility checker and converter, and automatic OpenLiteSpeed reload when a `.htaccess` changes
- **SSL/TLS** - Let's Encrypt with auto-renewal, custom certificate upload, Force HTTPS
- **Panel address** - Give the panel its own domain with a Let's Encrypt certificate; `https://<ip>:8443` always stays as the way in
- **HTTP auth** - Password-protected folders, never cached by a shared cache (Cloudflare)
- **File manager** - Ace Editor, resumable uploads (tus), compress/extract, permissions, search, trash; every action runs through `os.Root`, so a website user cannot redirect the root agent with a link
- **Terminal** - Per-website jailed terminal with a 5-layer sandbox, idle timeout, and an on/off switch
- **PHP** - Per-site PHP 8.2–8.5, per-site settings, global PHP security presets that keep WordPress working, manual lsphp updates through package protection

**WordPress**
- **One-click WordPress install** - From the wizard or a website's Apps tab, checksummed download, run as the website's user in a sandbox
- **WordPress Toolkit** - Every WordPress site on the server in one list; core, plugin and theme updates with a backup first and an automatic restore when the update fails; file checksum verification; one-time admin login; security hardening rules; debug and auto-update settings; changing the site's address to the website's domain
- **Staging copies** - Clone a site to a password-protected staging copy, and refresh it from production

**Databases**
- **MariaDB management** - Server-level administration plus a database tab per website (create, delete, users)
- **Database backups and restores** - Manual and scheduled dumps, restore into a website's database with a safety copy and Undo, import of `.sql`/`.sql.gz` files up to 50 GB, size and time limits learned from the server

**Backups**
- **Website backups** - Full or files-only, zstd archives, read as the website's user, differential backups (a full every N), free-space checks before anything is written, schedules, a server backup policy for owners
- **Restore center** - One page to restore files and databases from here or from an off-server place, with a check before anything changes and Undo of a files restore
- **Off-server copies** - Up to three places at once: S3-compatible storage (AWS, Cloudflare R2, Backblaze B2, Wasabi and more), SFTP, Dropbox, pCloud, Koofr. Encrypted with age to a backup decryption key the server never stores, read back and verified, with retention per place
- **KiwiPanel's own state** - Daily copies of the panel itself, restorable with `kiwipanel panel restore` or the `kiwi` bash tool even when the panel cannot start

**Migration**
- **Import a website** - Bring one website from another KiwiPanel's backups
- **Move a server here** - Bring a whole KiwiPanel server (owners, plans, websites, databases, certificates, schedules) from its off-server copies, or directly server to server over SSH without any storage in between, streamed so the old server needs little free disk
- **From another panel** - Connect to an old server over SSH and import its websites from aaPanel, CloudPanel, CyberPanel, FastPanel, HestiaCP, WPTangToc or a server without a panel; each import is checked against the old site before it opens, with a report of what is left to do
- **Move this server away** - Prepare a server for moving: holds the sites, takes fresh backups, proves every copy at the place

**Users, plans and limits**
- **Users and roles** - Root administrator, administrators, clients, read-only demo accounts; each client has its own Linux account and home
- **Plans** - Limits for websites, domains, databases and disk; refusals that name the plan and its numbers
- **Disk limits** - Files and databases measured per client, enforced before every large write, optional hard limits through Linux group quotas

**Server and security**
- **Dashboard and health** - Live metrics, service control, a health report with 40+ checks, public status endpoint with support tokens
- **Watchdog** - Restarts OpenLiteSpeed, MariaDB and Redis after a crash, even when systemd gave up
- **Updates** - Signed, checksummed self-update of panel and agent with database backup and rollback; OpenLiteSpeed updates with website checks and rollback; system updates
- **Rescue token** - Root-level changes (root's SSH keys, SSH settings, the firewall switch, the root terminal) need a token only the server owner holds
- **SSH and firewall** - Root's SSH keys read from what sshd really uses, port and password settings with 30-second auto-rollback, UFW/firewalld rules, Fail2ban
- **System tools** - Hostname, timezone, swap, processes, open ports, disk usage, scheduled reboot, NTP, DNS resolvers, sysctl presets, cron viewer, audit log from the journal
- **Privilege separation** - The web panel runs unprivileged; a root agent does host work only through a typed, validated local API
- **CLI** - `kiwipanel` for checks, diagnostics, hardening, backups, restore, migration and password reset; `kiwi` (bash) for rescue when nothing else runs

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

Review and apply an available release from **Dashboard → System → Update**.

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

Use `--steps=base_system,swap` to select exact names, in any order; execution and
verification always follow installer order:
`swap,base_system,firewall,ssl,mariadb,config,panel,ols,finalize`.
Combine with `--verify-only` to check just those steps. Unknown options/names,
empty lists/elements, whitespace, duplicates, and repeated options are rejected.

Exit status: **0** means all selected checks passed (or selected installation
steps completed); **1** means a check, prerequisite, or installation failed;
**2** means invalid arguments. Verification reports every selected result and a
failure count, never installation success. Existing completion markers are not
proof that a check passes and are never removed by verification.

Checks are deliberately observational: cron activity; swap/RAM; firewall backend
rules for panel ingress and Fail2Ban service activity; certificate presence and
expiry; MariaDB service activity and stored credential presence; config presence;
panel/agent service activity and token files; OLS service/listener; and panel DB
file presence. They **do not** validate database credentials, full firewall policy,
admin creation, HTTP readiness, or artifact integrity. No SQL or HTTP health
requests are made, avoiding request-triggered application/database logs.

Without `--verify-only`, selective installation remains a fresh/interrupted-host
bootstrap, **not** an installed-host repair/update tool. Omitted prerequisites
are checked before any bootstrap mutation and are never silently installed:
firewall/MariaDB/OLS require base system; config requires base system and MariaDB;
panel requires base system, SSL, MariaDB and config; finalize requires all other
steps. Selected prerequisites run first in canonical order. A passing prerequisite
probe is only the baseline observation described above, not a readiness guarantee.
The existing shared bootstrap (downloads, accounts, scaffold and permissions)
still runs for accepted selective installations. A subset reports partial completion
and does not create the full-install or finalize completion marker. Selecting all
nine steps retains full-install behavior. Durable installed-host evidence still
blocks later bootstrap runs, even after a selective run published binaries; use
the documented update/operator workflows rather than bypassing that protection.

### Functional readiness

Run [`sudo bash install --readiness-check`](install:46) using the downloaded
installer, or [`sudo kiwipanel panel readiness`](cmd/cli/panel/readiness.go:20)
directly. The installer delegates to the installed CLI before prerequisites,
helper loading, logs, locks, or mutations, preserving its output and exit status.
It does not install a missing binary. Duplicate readiness flags and combinations
with [`--verify-only`](install:28) or [`--steps`](install:38) are rejected with exit 2.

Readiness checks configuration, the panel readiness endpoint, application MariaDB
credentials, basic OpenLiteSpeed HTTP response, and an enabled root administrator.
Unlike observational verification, it makes HTTP/SQL requests (which may generate
server logs) and uses a temporary credential file; it performs no repairs.
Exit 0 means ready, 1 means checks failed, and 2 means invalid arguments;
launch failures retain their shell status (for example, 127 for a missing CLI).

Full installs, including explicitly selecting all nine steps, run readiness once
**after finalization/admin creation and before the success banner**. If it fails,
the installer exits nonzero and reports that installation steps completed but
readiness failed, without claiming success or automatically repairing/rolling back.
Completed-step markers remain intact; they are not proof of readiness. Diagnose
failed checks and rerun the readiness command rather than rerunning the bootstrap.
Partial installs do not automatically run readiness; observational verification
remains unchanged.

#### Mandatory bootstrap release identity and SHA-256 verification

Before downloading any release artifact, the bootstrap selects exactly one catalog
record for the stable-channel version, `linux`, and the detected `amd64` or `arm64`
architecture. That record must carry non-empty JSON-string `version`, `os`, and `arch`
identity fields plus all three direct URLs: `download_url` (panel),
`agent_download_url`, and `scaffold_url`. Each must equal its canonical public GitHub
release URL for that same `v<version>` tag and architecture: panel
`kiwipanel-linux-<arch>`, agent `kiwipanel-agent-linux-<arch>`, and shared
`kiwipanel-scaffold.zip`. The bootstrap never derives companion URLs by substituting
another URL; a wrong scheme, host, repository, tag, filename, architecture, query,
fragment, or traversal-shaped path fails before a download. HTTPS redirects are
restricted to HTTPS.

The same selected record must provide `sha256` (panel), `agent_sha256`, and
`scaffold_sha256` as JSON strings containing exactly 64 lowercase hexadecimal
characters. The bootstrap compares each downloaded artifact's SHA-256 before the
scaffold is extracted or any downloaded panel/agent binary can be installed or
executed. Missing, `null`, empty, `Not provided`, non-string, malformed, hash-tool
failure, mismatched metadata/artifacts, ambiguous matching records, and legacy records
without the new direct URLs fail closed. This is an intentional catalog compatibility
break; publish a complete schema-3 record before promotion.

This validates public catalog-to-asset binding and downloaded bytes, not publisher
authorization/signing, private staging, archive safety, cleanup, ownership hardening,
or updater design.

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
  - Virtual host creation with auto-generated per-site Linux user (`{owner}_{4-hex}`)
  - Client home directory + UID/GID collision resilience (agent retry + panel DB sync)
  - Confirmation page with directory structure preview
  - Document root configuration
  - PHP version selection (8.2, 8.3, 8.4, 8.5)
  - Website suspension/activation
  - Domain configuration
  - Site-type guards (defense-in-depth: incompatible features return 404)
  - Website permission verification with fix commands
- [x] Database management (create/delete users & databases)
- [x] File manager with Ace Editor, upload (tus protocol), download, compress/decompress, chmod, search, trash
- [x] Safe defaults for permissions and filesystem layout with per-website Linux users
- [x] Non-destructive config generation (no silent overwrites)
- [x] Per-website jailed terminal with systemd sandbox and Linux user isolation
- [x] PHP version per site with suEXEC + lsphp pools
- [x] SSL/TLS management:
  - Free Let's Encrypt certificates (automated issuance + renewal)
  - Custom certificate upload
  - Certificate removal and renewal
  - Force HTTPS toggle
  - OLS virtual host SSL configuration
- [x] Plans & quotas system with enforcement (websites, domains, databases, disk, feature toggles)
- [x] Demo mode (read-only admin account for showcasing)

---

### Phase 2 — Security & Hardening ✅ COMPLETE
**Goal:** Secure-by-default without hiding the system.

- [x] Security audit via `kiwipanel check` and the health report
- [x] Firewall management (UFW / firewalld) with preview and auto-rollback
- [x] Website terminal sandbox (systemd transient service, UID isolation, command guard, PATH restriction, rcfile, PAM limits)
- [x] Website settings (general, security, static content, limits, index files, HTTP auth, redirects, danger zone)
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
- [x] WordPress Toolkit (updates with automatic restore, verification, one-time login, hardening, address change)
- [x] WordPress staging copies with refresh from production
- [x] Import one website from another KiwiPanel
- [x] Move a whole KiwiPanel server, through a backup place or directly over SSH (streamed)
- [x] Import from aaPanel, CloudPanel, CyberPanel, FastPanel, HestiaCP, WPTangToc and panel-less servers
- [ ] cPanel and DirectAdmin import
- [ ] Push a staging copy back to production
- [ ] An attached disk as a backup place

---

### Phase 5 — Hardening & Operations ⬜ PLANNED
**Goal:** Fewer surprises for whoever runs the server.

- [ ] Alerts by email and webhooks (Slack, Discord)
- [ ] Two-factor authentication
- [ ] A weekly fresh-install and update drill on every supported distribution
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

> 📋 See [plans/ideas.md](plans/ideas.md) for the full 31-item feature roadmap with implementation details, design decisions, and strategic rationale.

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
