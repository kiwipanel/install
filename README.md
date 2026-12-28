# KiwiPanel

![License](https://img.shields.io/badge/license-BSL-blue)
![Go Version](https://img.shields.io/badge/go-1.25+-00ADD8)
![Status](https://img.shields.io/badge/status-pre--alpha-red)
[![Version](https://img.shields.io/github/v/release/kiwipanel/install?include_prereleases&label=version&color=green)](https://github.com/kiwipanel/install/releases)
[![Tests](https://github.com/kiwipanel/kiwipanel/actions/workflows/tests.yml/badge.svg)](https://github.com/kiwipanel/kiwipanel/actions/workflows/tests.yml)
[![Codacy Badge](https://app.codacy.com/project/badge/Grade/b1233420d6264734b6c79190bf03c354)](https://app.codacy.com/gh/kiwipanel/kiwipanel/dashboard?utm_source=gh&utm_medium=referral&utm_content=&utm_campaign=Badge_grade)
[![CircleCI](https://dl.circleci.com/status-badge/img/circleci/TdHcDLcKj4TGLSEydex7c4/KrDmj7ZSgx9CfqJDYaGqiU/tree/main.svg?style=svg&circle-token=CCIPRJ_Z5NjRKWznnW6hUrw8iWKk_72e33c3a3ad5ea0b1da43e617f5287a3cb19e53a)](https://dl.circleci.com/status-badge/redirect/circleci/TdHcDLcKj4TGLSEydex7c4/KrDmj7ZSgx9CfqJDYaGqiU/tree/main)

[![codecov](https://codecov.io/github/kiwipanel/kiwipanel/graph/badge.svg?token=LRQW6YYSOC)](https://codecov.io/github/kiwipanel/kiwipanel)

## KiwiPanel

⚠️ WARNING: PRE-ALPHA RELEASE - DO NOT DEPLOY TO PRODUCTION

KiwiPanel is a lightweight, source-available server control panel for managing a **LOMP stack**  
(Linux, OpenLiteSpeed, MariaDB, PHP).

It focuses on simplicity, transparency, and sane defaults — without bloat or lock-in.

### Where KiwiPanel stands

KiwiPanel has been in development since **13 January 2024**. The latest release is **v0.9.58** (28 December 2026;
see [the releases](https://github.com/kiwipanel/install/releases)), and this page describes what it holds. Features
are covered by tests and, almost all of them, tried on real servers (Ubuntu 22.04/24.04/26.04, Debian 12/13,
AlmaLinux 9/10) before they are called done. It is still pre-alpha: the database schema can change between
releases, and such a change means reinstalling.

**The last three releases:**

- **v0.9.58** (28 December 2026) - Faster pages: pages are sent compressed, the browser keeps CSS and scripts until
  a release changes them, the dashboard no longer looks up the visitor's address, and the panel's scripts and styles
  come from the panel itself instead of outside CDNs; the video player fixed; a Reset button that did nothing
  removed. Updates in place from v0.9.54.
- **v0.9.57** (26 December 2026) - Google Drive as a place to import a website or move a server from, on the
  Migrate pages; `kiwi inspect`, a read-only first look at a server you think was hacked; `kiwi` slimmed down (its
  restore and a few rarely used commands removed: KiwiPanel's own copies are restored with
  `kiwipanel panel restore`); clearer wording on the off-server copies page; a Force HTTPS fix. Updates in place
  from v0.9.54.
- **v0.9.56** (25 December 2026) - An update refuses to start while a backup, restore, import, WordPress job or
  package job runs, and no such job starts during an update; files that older installs left behind and no release
  reads are removed; an HSTS switch on each website's SSL page; the `kiwi` rescue tool gains `verify`, `fix`,
  `unban`, `space` and `report`. Updates in place from v0.9.54 and v0.9.55.

**v0.9.54 and v0.9.53 changed the database:** a server on v0.9.53 or older cannot update in place (the updater
refuses before it stops anything). Install the latest release on a fresh server and use
**Migrate › Move a server here** to bring everything across.

**Since v0.9.53, website and client users have no SSH login** (a hacked website could otherwise give itself a shell
through `~/.ssh/authorized_keys`). A key placed by hand in a website user's `~/.ssh`, a git deploy key included, no
longer works: use the website's **SFTP** tab instead.

### Key Features

**Websites**
- **Website management** - Create and delete websites on OpenLiteSpeed, with three site types: PHP, Reverse Proxy (whole site) and Static; domains and aliases are set when the website is created
- **Website creation wizard** - A Linux user per website, a client home per owner, optional database, optional WordPress, auto-generated client credentials; validated before anything is written, removed whole if a step fails
- **Isolation** - Each website's folder is closed to every other website and client (`0710`, checked and repaired daily); `open_basedir` and `disable_functions` on by default; PHP's applied settings verified by asking PHP itself; every PHP and static website refuses `.git`, `.svn`, `.hg`, `.env` and `.ht*` files (since v0.9.53)
- **SFTP for each website** (new in v0.9.53; tried on Ubuntu 22.04, 24.04 and 26.04 and AlmaLinux 9.9 and 10.3, OpenSSH 8.9 to 10.2) - Upload and download a website's files with an SFTP program (FileZilla, WinSCP, Cyberduck, VS Code), from the website's **SFTP** tab: the website's own user, locked into its folder, one named key per person with its last login (a generated password only as a last resort, shown once and kept by nobody), never a shell, a tunnel, rsync or git over SSH. Suspending the website or moving it to Recently deleted closes it at once; a plan's **SFTP access** switch decides whether its owners may use it. Website and client users otherwise have no SSH login at all, so a hacked website can no longer give itself one by writing `~/.ssh/authorized_keys`
- **Recently deleted** - A deleted website waits (14 days by default) with its files, databases and certificate, and can be restored in one click
- **Suspend a website** (new in v0.9.53) - An administrator takes a website offline in one click, with a reason its owner sees: every address answers 403 and none of its code runs, its cron jobs stop and its certificate waits, while its files, databases and backups are kept; Resume puts it back. Only an administrator can resume it, and a server move keeps it suspended
- **Website settings** (new in v0.9.53) - Compression, browser caching, index files, directory listing, redirects, hotlink protection, blocked IP addresses and the number of PHP processes, set per website and applied in OpenLiteSpeed, each proven by a request on a real server; a save OpenLiteSpeed refuses changes nothing, and a backup or a move carries them
- **Reverse proxy** - Whole-site proxy or per-path rules, with SSRF and DNS-rebinding protection, WebSockets, health checks
- **Rewrite rules & .htaccess** - Rewrite rule management, `.htaccess` compatibility checker and converter, and automatic OpenLiteSpeed reload when a `.htaccess` changes
- **SSL/TLS** - Let's Encrypt with auto-renewal, custom certificate upload, Force HTTPS, and an HSTS switch per website (since v0.9.56)
- **Panel address** - Give the panel its own domain with a Let's Encrypt certificate; `https://<ip>:8443` always stays as the way in
- **HTTP auth** - Password-protected folders for PHP, static and reverse proxy websites, never cached by a shared cache (Cloudflare)
- **File manager** - Ace Editor, resumable uploads (tus), compress/extract, permissions, search, trash; every action runs through `os.Root`, so a website user cannot redirect the root agent with a link
- **Terminal** - Per-website sandboxed terminal (5 layers: systemd sandbox, the website's own Linux user, command guard, restricted PATH, rcfile), idle timeout, an on/off switch, and recorded sessions an administrator can review and download; `php` in a website's terminal and cron jobs is the website's own PHP version, and Composer and WP-CLI run with it once installed on **Settings › Applications** (nothing installed by default; since v0.9.54)
- **PHP** - PHP 8.3–8.5 installed by default, chosen per site, with per-site settings; global security presets that keep WordPress working; per version a php.ini editor, extensions, LSAPI worker limits, phpinfo and logs; an optional switch letting owners add their own php.ini directives; manual lsphp updates through package protection
- **Install and remove PHP versions and extensions** (new in v0.9.54; tried on Ubuntu 22.04, 24.04 and 26.04, Debian 12 and AlmaLinux 9.9 and 10.3) - PHP 8.1 to 8.6 from **Settings › Applications**, extensions from each version's page, only from LiteSpeed's repository and never by a typed package name. The package manager's own trial is shown before anything runs, and a change that would also upgrade other packages is refused; a version a website (or OpenLiteSpeed itself) uses cannot be removed; PHP restarts without cutting running requests; an extension the websites cannot load (one that does not fit in their memory limit) is removed again. One job at a time, waiting for the system's automatic updates; a job cut by a crash or a power cut is finished by the next one
- **Object cache for each website** (new in v0.9.54; tried on Ubuntu 22.04 and 26.04 and AlmaLinux 10.3) - Valkey (or Redis where the system offers no Valkey) installed from **Settings › Applications**, nothing installed by default, then turned on per website from its **Settings › Object Cache**: each website gets a cache of its own, run as its own Linux user, reachable only through a socket no other website can open, with no network port and no admin commands, limited in memory (32 MB by default) with a server-wide cap so caches never take the server's memory. WordPress with LiteSpeed Cache is pointed at it and checked. It pauses while the website is suspended or in Recently deleted, comes back after a crash, a reboot or a package update, and owners may turn it on themselves unless an administrator switches that off
- **Node.js for each website** (new in v0.9.54; tried on AlmaLinux 10.3 and Ubuntu 22.04) - Node.js's official builds installed from **Settings › Applications**, several versions side by side, nothing installed by default; each one checked against the Node.js release keys' signature before it is used, and updated daily the same way. Each website chooses its version on its **Settings › Node.js** (or follows the server's default): its terminal and cron jobs get `node`, `npm` and `npx` of that version, `npm install -g` goes into the website's own folder, and a program you run yourself has one stable path that follows the choice. Installing a newer version never moves a website that already has Node.js, and a version a website chose cannot be removed
- **Cron jobs** (new, December 2026; tried on Ubuntu 22.04, 24.04 and 26.04, Debian 12 and 13, AlmaLinux 9 and 10) - Scheduled jobs per website, run as the website's own Linux user in a systemd timer and sandbox, never as root: WordPress cron and Laravel scheduler presets, or a custom command; a time limit, no overlapping runs, Run now, results and output, alerts when a job keeps failing. Jobs pause with the website (suspended, Recently deleted, owner suspended) and come back switched off after a restore or a move. Times are the server's, and a job warns ahead when a daylight-saving change will skip its run; a run missed while the server was off is made up once when it starts again. Administrators see every website's jobs on one page, **System › Cron Jobs**, with Pause all and Resume all, beside the server's own cron jobs

**WordPress**
- **One-click WordPress install** - From the wizard or a website's Apps tab, checksummed download, run as the website's user in a sandbox
- **WordPress Toolkit** - Every WordPress site on the server in one list; core, plugin and theme updates with a backup first and an automatic restore when the update fails; file checksum verification; one-time admin login; security hardening rules; debug and auto-update settings; changing the site's address to the website's domain
- **Staging copies** - Clone a site to a password-protected staging copy, and refresh it from production

**Databases**
- **MariaDB management** - Server-level administration plus a database tab per website (create, delete, users)
- **Database browser** (new in v0.9.54; tried on Ubuntu 22.04, 24.04 and 26.04, Debian 12 and 13, AlmaLinux 9.9 and 10.3 and Rocky 9.9, in Chrome, Firefox and Safari's engine) - Adminer for one website database at a time, opened from the Database tab: installed by the root administrator on **Settings › Applications** at a DNS name of its own (`db.example.com`) with a Let's Encrypt certificate, nothing installed by default. Each Open makes a temporary MariaDB account for that one database (never `root`, never another database), signed in by a one-time link that only the panel's own page can use; it lasts 60 minutes at most and is closed at once by Close, a sign-out, a suspension, a password change, the website going offline, or a restore, Empty website or delete of that database. Its PHP runs as its own Linux user with no network access; statements over 300 seconds are ended. The dialog shows the database's last backup and whether a copy off the server was checked, with Back up now; owners may use it on their own websites unless the root administrator switches that off
- **Database backups and restores** - Manual and scheduled dumps, restore into a website's database with a safety copy and Undo, import of large `.sql`/`.sql.gz` files (the limit follows the longest-restore setting and the server's measured speed)

**Backups**
- **Website backups** - Full or files-only, zstd archives, read as the website's user, differential backups (a full every N), free-space checks before anything is written, schedules, a server backup policy for owners
- **Restore center** - One page to restore files and databases from here or from an off-server place, with a check before anything changes and Undo of a files restore
- **Off-server copies** - Up to three places at once: S3-compatible storage (AWS, Cloudflare R2, Backblaze B2, Wasabi and more), SFTP, Dropbox, pCloud, Koofr, Box, Google Drive. Encrypted with age to a backup decryption key the server never stores, read back and verified, with retention per place. Box (new, December 2026, tried with a real Box account) signs in once with `rclone authorize "box"`: Box renews its token at every use and ends the old one, so KiwiPanel keeps the newest itself; a backup larger than the Box plan allows in one file is named on the place's card instead of failing every day. Google Drive (since v0.9.52, with KiwiPanel's own Google app, verified by Google) signs in with a short code at google.com/device, nothing to install, and KiwiPanel sees only the files it made in the Drive. If this server's folder is put in Drive's trash, moved or doubled, copying stops and the card says how to put it back, rather than starting a second folder and losing sight of the first; copies someone deletes at any place are named as missing
- **KiwiPanel's own state** - Daily copies of the panel itself, restorable with `kiwipanel panel restore` even when the panel cannot start, each copy with written manual steps

**Migration**
- **Import a website** - Bring one website from another KiwiPanel's backups
- **Move a server here** - Bring a whole KiwiPanel server (owners, plans, websites, databases, certificates, schedules) from its off-server copies (a Google Drive folder too, since v0.9.57), or directly server to server over SSH without any storage in between, streamed so the old server needs little free disk
- **From another panel** - Connect to an old server over SSH and import its websites from aaPanel, CloudPanel, CyberPanel, FastPanel, HestiaCP, Virtualmin (Apache or nginx, sub-servers and alias servers included), WPTangToc OLS, or a server with nginx or Apache set up by hand; each import is checked against the old site before it opens, with a report of what is left to do; the old server's cron jobs are listed on the website as suggestions, each added with one click
- **Move this server away** - Prepare a server for moving: puts WordPress sites in maintenance, takes a fresh backup of every site, proves every copy at the place

**Users, plans and limits**
- **Users and roles** - Root administrator, administrators, clients, read-only demo accounts; each client has its own Linux account and home
- **Plans** - Limits for websites, domains, databases, disk and cron jobs (presets and custom commands allowed, most jobs per website, shortest interval); refusals that name the plan and its numbers
- **Disk limits** - Files and databases measured per client; once "Enforce disk limits" is turned on, checked before every large write; optional hard limits through Linux group quotas

**Server and security**
- **Dashboard and health** - Live metrics and history charts, service control, a health report with 40+ checks, public status endpoint with support tokens
- **Alerts that leave the server** (new, December 2026; tried on Ubuntu 22.04 and 24.04, AlmaLinux 10.3 and Debian 12) - Problems reach the administrator without opening the panel: once when they start, once when they clear, never repeated every few minutes, set up on **Settings › Notifications**. Channels: email (SMTP), Telegram and webhooks (generic JSON, ntfy, Slack, Discord), plus a heartbeat to an outside monitor (healthchecks.io, Uptime Kuma) for when the server itself is down; a daily list of what is still open, pause and acknowledge. Alerts: backups that stop succeeding (websites, databases, KiwiPanel's own copy, off-server copies), disk space and inodes, certificates about to expire, services that keep crashing (even when systemd restarts them) or could not be brought back, the panel itself crash-looping, the agent not answering, failed KiwiPanel and OpenLiteSpeed updates, a short list of health checks, the rescue token used, password guessing on the panel (since v0.9.53), a right password stopped by two-factor sign-in (since v0.9.54); cron jobs and client disk limits optional. Passwords and tokens are encrypted and never shown again; a settings change, and a message that could not be delivered for a day, are recorded in the events log
- **Watchdog** - Restarts OpenLiteSpeed, MariaDB and Redis (when installed) after a crash, even when systemd gave up
- **Updates** - Signed, checksummed self-update of panel and agent. The new release's database changes are tried on a copy before anything stops; a failed update puts back the previous release and its database, and the page says which step failed (since v0.9.55). An update refuses to start while a backup, restore, import or other job runs, and no job starts during one (since v0.9.56). OpenLiteSpeed updates with website checks and rollback; system updates
- **Rescue token** - Root-level changes need a token only the server owner holds: root's SSH keys, SSH settings, the firewall switch, and the rescue terminal and rescue file manager (root's own terminal and file manager inside the panel)
- **Two-factor sign-in** (new in v0.9.54; tried on Ubuntu 22.04 and 26.04 and AlmaLinux 10.3) - A code from any authenticator app after the password, set up from **My Profile › Two-factor sign-in** with a QR code; 10 recovery codes shown once and kept only as fingerprints, replaced in one click; 5 wrong codes lock the account's code step (15 minutes, doubling), and a code a few minutes old is told apart from a guess. A right password stopped by its code alerts the administrators. An administrator, or root on the server (`kiwipanel 2fa reset`, even with the panel stopped), turns it off for a lost phone, with a new password when someone else may know the old one; the root administrator's own needs the rescue token
- **SSH and firewall** - Root's SSH keys read from what sshd really uses, port and password settings with 30-second auto-rollback, UFW/firewalld rules, Fail2ban for SSH and for the panel's sign-ins (an address that keeps guessing passwords is banned from the panel's port only, never from SSH or the websites; since v0.9.53); website and client users have no SSH login of any kind, only their website's SFTP (since v0.9.53)
- **PHP security audit page** - One PHP file to upload into any website, on KiwiPanel or another panel: what that website's code can reach (other websites, system files, secrets, local services, cloud metadata, its own SSH login) with a score out of 100 and how to fix each finding; the report hides the domain, users and addresses so it can be shared (`test/isolated_public.php`, the page at [kiwipanel.org/safe.php](https://kiwipanel.org/safe.php))
- **Activity log** - Who did what in the panel, server-wide and per website; clients see their own, without administrators' addresses
- **Passcode gate** - The panel answers only at `https://<ip>:8443/<passcode>`; change the passcode with `kiwipanel passcode`
- **System tools** - Hostname, timezone, locale, swap, processes, open ports, disk usage, scheduled reboot, NTP, DNS resolvers, sysctl presets, journal size, out-of-memory history, the server's own cron jobs (read-only, on System › Cron Jobs), audit log from the journal
- **Privilege separation** - The web panel runs unprivileged; a root agent does host work only through a validated local API. The web server's configuration belongs to root, so the panel's own account cannot rewrite what root loads (since v0.9.54)
- **CLI** - `kiwipanel` for checks, diagnostics, hardening, repairs (`repair vhosts`, `repair linux-users`, `repair lsws`), backups, restore, migration, password reset, turning the panel off and on (`maintain lock|unlock`) and hiding the server's default page behind a decoy (`mask`); `kiwi` (bash) for rescue when nothing else runs: status with hints on what is wrong, since v0.9.57 `kiwi inspect` (a read-only first look at a server you think was hacked), and since v0.9.56 `kiwi verify` (the installed binaries against the release's published checksums), `kiwi fix`, `kiwi unban <ip>`, `kiwi space` and `kiwi report` (a masked report to send when asking for help)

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
- Minimum 512MB RAM with swap, which the installer creates (1GB is better); an LXC or OpenVZ container without swap needs 1GB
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

Nothing below Phase 5 is decided until it is built.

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
- [x] `kiwi inspect`: a read-only first look at a server you think was hacked (in v0.9.57)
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
- [x] Website settings: HTTP auth, rewrite rules, PHP, SSL, danger zone
- [x] PHP security: `open_basedir`, `disable_functions` presets, global hardening, audit trail
- [x] Fail2ban integration
- [x] SSH hardening (port, password login, root's keys) with rollback timer
- [x] System settings and tools (hostname, timezone, swap, updates, processes, ports, disk, reboot, NTP, DNS, sysctl, Cron Jobs page, audit log)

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
- [x] Alerts by email, Telegram and webhooks (Slack, Discord, ntfy), with a heartbeat to an outside monitor

---

### Phase 4 — Backups off the server, apps and migration 🟡 MOSTLY DONE
**Goal:** Keep data safe off the server, run WordPress well, and make moving to KiwiPanel easy.

- [x] Off-server copies to up to three places (S3-compatible, SFTP, Dropbox, pCloud, Koofr, Box), age-encrypted, verified, with retention
- [x] Box as a place, its one-use token kept renewed on the server (tried on a real account: copies, readback, a restore, a renewal across an agent restart)
- [x] Google Drive as a place (v0.9.52, KiwiPanel's own Google app, verified by Google)
- [x] A Google Drive folder as the source on the Migrate pages: import a website or move a server from it (in v0.9.57)
- [x] One-click WordPress install
- [x] Website cron jobs, run as the website's user (tried on Ubuntu, Debian and AlmaLinux)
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

### Phase 5 — Before the schema freeze ⬜ NEXT
**Goal:** settle what the frozen database and the on-disk layout must hold, then freeze at the first release that keeps users' data.

- [x] The updater refuses a release whose database would not start on this server, before it stops anything (in v0.9.53)
- [x] Suspending a website takes it offline: every address answers 403, its cron jobs stop, only an administrator suspends or resumes, a move keeps it suspended (in v0.9.53)
- [x] The website settings that were saved but never applied now really apply: compression, browser caching, index files, directory listing, redirects, hotlink protection, blocked IP addresses and PHP processes, each proven by a request; a backup or move carries them (in v0.9.53)
- [x] PHP websites no longer stall above 10 PHP requests at once on a server with more than one CPU (in v0.9.53)
- [x] Every PHP and static website refuses dot-files (`.git`, `.env`, `.htaccess`) (in v0.9.53)
- [x] Two-factor authentication designed and built (in v0.9.54)
- [x] SFTP folder layout decided and built: an SFTP login is chrooted at its client's folder, made root's (in v0.9.53)
- [x] The web server's configuration is root's: the panel's own account can no longer rewrite what root loads (in v0.9.54)
- [x] The Let's Encrypt challenge folder moved out of the websites' own files, so an owner deleting it no longer breaks the web server's configuration check (in v0.9.54)
- [x] Access and error logs written again on OpenLiteSpeed 1.9.6, whose workers run as a new account (in v0.9.54)
- [x] A release's database changes are tried on a copy before the update stops anything (in v0.9.55)
- [x] A failed update puts back the previous release and its database; a panel refuses to start on a database a newer release changed (in v0.9.55)
- [x] The migration code a frozen schema needs, tried with a test migration: fresh install and upgrade end with the same database (in v0.9.55)
- [x] Website templates, the scripts root runs and unit settings travel inside the agent and reach updated servers (in v0.9.55); files older installs left behind are removed (in v0.9.56)
- [x] An update waits for running jobs, and no job starts during an update (in v0.9.56)
- [x] By-hand steps for an update cut off in the middle, in the docs (in v0.9.55)
- [ ] Schema freeze (from then on, upgrades by migration instead of reinstall)

---

### Phase 6 — Security, WordPress and operations ⬜ PLANNED
**Goal:** the panel's own security, people hosting WordPress, and fewer surprises for whoever runs the server.

The panel's security
- [x] Two-factor authentication: an authenticator app and 10 recovery codes, a lock on wrong codes, an alert when a right password is stopped by its code; an administrator or root (`kiwipanel 2fa reset`) can turn it off for a lost phone; passkeys later (in v0.9.54)
- [x] Your sessions: where you are signed in, sign out one or all; a history of panel sign-ins, and an alert when an administrator signs in from a browser the account has never used (in v0.9.53)
- [x] Password guessing on the panel: an alert when an account or the whole panel gets many failed sign-ins, and a Fail2ban ban, on the panel's port only, for an address that keeps guessing (in v0.9.53)
- [ ] Fail2ban for websites (WordPress logins, xmlrpc), with the real visitor address behind Cloudflare

WordPress and websites
- [ ] Warn about vulnerable WordPress plugins and themes
- [ ] WordPress hardening rules on by default for new installs
- [ ] LiteSpeed Cache managed from the panel (install, purge, status)
- [x] SFTP for each website: its own user, chrooted, keys first, never a shell (in v0.9.53)
- [x] A database browser (Adminer) on its own address, signed in with a short-lived account for one database (in v0.9.54)
- [ ] Outgoing mail that works: a local relay to your SMTP provider, with a cap per website

Certificates
- [ ] Let's Encrypt by DNS (manual TXT record) for wildcards and servers behind a proxy
- [ ] Cloudflare Origin CA certificates accepted as custom certificates
- [ ] Check the domain points here before asking Let's Encrypt

Running the server
- [ ] A first-run checklist and one "Needs attention" page for the whole server, including PHP versions past their security support
- [ ] Test that backups really restore, not only that their bytes match
- [ ] A weekly fresh-install and update drill on every supported distribution
- [ ] Website uptime checks (a site that stops answering raises an alert)
- [ ] Measure and publish KiwiPanel's own memory and disk footprint on a 1 GB server
- [ ] Size the server from its RAM and CPUs: MariaDB, PHP workers, kernel settings, applied at install, shown and offered later, a resize noticed
- [ ] BBR congestion control and Transparent Huge Pages off
- [ ] Protect the off-server storage account from a hacked server
- [x] Install and remove PHP versions and extensions from Settings → Applications, each change checked with the package manager first and proven on the websites, an extension the websites cannot use removed again (in v0.9.54)
- [x] Composer and WP-CLI in website terminals and cron jobs, with the website's own PHP version (in v0.9.54)
- [x] A Valkey or Redis object cache for each website, run as the website's own user behind a socket only it can open (in v0.9.54)
- [x] Node.js versions side by side, one chosen per website for its terminal, cron jobs and own programs (in v0.9.54)
- [ ] A public demo server and a Proxmox community script

---

### Phase 7 — For developers ⬜ PLANNED
**Goal:** run more than PHP, and finish what is half there.

- [ ] Config drift detection for the website settings
- [ ] Limit who can reach the panel's sign-in page (addresses, enforced in the firewall)
- [ ] Block addresses or countries per website
- [ ] Node.js and Python apps that KiwiPanel starts and keeps running
- [ ] Git deploy with a webhook and a deploy script
- [ ] Remote access to a database (through an administrator's SSH tunnel first; website SFTP logins never tunnel)
- [ ] Cloudflare DNS: records, DNS-01 certificates and Tunnel
- [ ] Traffic per website
- [ ] Malware scan (plugin and theme files checked against wordpress.org first)
- [ ] Every panel action available from the CLI, showing its steps before `--apply`
- [ ] A report after importing from another panel
- [ ] MariaDB tuning page and slow-query view
- [ ] Search across the panel
- [ ] Import from Mini Panel

---

### Phase 8 — Ecosystem ⬜ LATER
**Goal:** features that grow the ecosystem.

- [ ] WAF for hosted sites (ModSecurity with the OWASP rules)
- [ ] JSON API with an OpenAPI spec and scoped tokens
- [ ] Per-website CPU and memory limits
- [ ] Prometheus-compatible metrics
- [ ] A disk limit per website (per client exists)
- [ ] More one-click apps (Laravel and others)
- [ ] Strictly typed agent protocol for every route
- [ ] SELinux policy (KiwiPanel sets SELinux to Permissive today) and AppArmor
- [ ] Docker, with its own security design (after the rest)
- [ ] Translations (Vietnamese first) — *decide at 1.0*

---

### Phase 9 — KiwiPanel Cloud ⬜ PLANNED
**Goal:** Services around the panel, and the commercial license.

- [ ] cloud.kiwipanel.com
- [ ] Offline license file for the commercial license
- [ ] KiwiPanel Cloud backups: off-server storage a hacked server cannot delete

---

### Kept for the future
- [ ] Resellers (WHM, DirectAdmin style): a reseller creates clients and plans within their own allowance, never touching the server

### Left out for now (not decided)
- DNS server and email hosting: deliverability and blocklists are a permanent job; outgoing mail and Cloudflare DNS cover the need
- Plain FTP: SFTP instead
- A choice of web servers or an app store: KiwiPanel is OpenLiteSpeed, MariaDB, PHP
- PHP versions without security support: the panel names them instead
- Website templates, for now
- Several servers in one panel — out of scope
- A one-time setup link instead of the installer's terminal output: the terminal is safer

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
