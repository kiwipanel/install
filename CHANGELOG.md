# Changelog

## v0.9.58 (2026-12-28)

- feat: browser will not keep the static files as cached, speed up dashboard
- feat: compress pages
- feat: stop checking ip, speed up loading on dashboard
- fixrd videojs
- feat: remove Reset button which does nothing
- feat: cleanup htxm and other lib dont use, use local libs jnstead of cdm
## v0.9.57 (2026-12-26)

- feat: clean up unneeded feature in the kiwi bash
- feat: added google driver as a source of remote backup server when import or restore
- feat: add kiwi inspect to the bash binary, using in emergency situation
- chore: improve the UIUX mostly wording in the off-shore backup page
- fixed ssl when is forced to use
## v0.9.56 (2026-12-25)

- feat: add helpful features for kiwi (independent binary in bash for rescuing
- fixed hst does not apply when switching, now it does
## v0.9.55 (2026-12-25)

- fixed: racing testing in github action does not pass, now fixed
- fixed: when running a test, using /usr folder as root can write data there
- fixed: test cases fail on cicd given the mistmatch betwween db created for testing
- feat: safeguard for updating, allowing to update kiwipanel file, not just binaries
- feat: update progress now shows the proper/more detail message when it is fail
## v0.9.54 (2026-12-24)

- chore: clean up docs, fixed issue on github action relating to leaking goroutine
- feat: set new user for ols to access log since 1.9.6
- feat: restructure circleci to avoid duplicate testing that consumes lots of time
- feat: increaset time alloted to circle ci to 40 minutes
- fixed: cicd - no longer check challenge folder on website when initialise vhost
- fixed: normal users (when panel is compromised, hopefully not, even) cannot edit vhost from now
- feat: move the ssl-challenge to root-owner folder to avoid user accidentally remove the folder, that in turn cases the openlitespeed -t fail
- feat: adminer phrase 4, drilled
- feat: adminer for opening db, only 60 minutes, need a domain for security
- fixed: upgrade csrf lib to the latest
- feat: installing application, round 2
- feat: added nodejs as an external option user can install via kiwipanel
- feat: install php version and extentions
- feat: security - setting up 2factor
## v0.9.53 (2026-12-19)

- feat: added/well actually it is a config so that fail2ban will also protect login route
- feat: managing session of users logged in and out
- feat: sftp implemented
- feat: settings in each website now work, proved with drills
- feat: suspended website now return 403
- feat: first step to frozen schema, preparing for releasing of 1.0 version
## v0.9.52 (2026-12-15)

- feat: added key to the github action - preparing to release
- feat: add password-protected for reverse-proxy site
- feat: backup to Google Drive
- feat: notification/alert when panel went wrong, supporting email, telegram and other channels
- feat: added box.com as remote server for backup
- feat: update timezone properly, remove unknown option in systemd config
- fixed: cron-job: four edge cases
## v0.9.51 (2026-12-10)

- fixed: test cases relating to cron
- feat: cron tested phrase 2
- feat: cron implemented, tested
- feat: do the drill when migrating virtualmin to kiwipanel, fixed curl missing on Debian 12
- feat: fix github action
- feat: fixed test case relating to ssh
- feat: moving between kiwipanel using streaming method
- feat: streaming when restoring websites from other panels, add tar and rsync by defaul when installing (almalinux does not ship these tools, weird
- feat: supporting migrating sites from cloudpanel, tested stage 2
- feat: supporting migrate data from Cloudpanel
- feat: migrate data from other panels, test phrase 3
- feat: migrate websites from other panels, step 3
- feat: migrate websites from other panels/scripts, step 2
- feat: migrate websites from other panels, step 1
- fixed: extract files does not maintain the proper permission
- feat: replace whole windows by Table's modal
## v0.9.50 (2026-12-03)

- feat: backup - verify step, done drill on live vps(s)
- feat: showing the limit of file, which is now 3M when restoring/migrating
- fixed : clean up after three backups
- feat: transfer huge size, tested with 15GB, might need more tests for huge size
- fixed,  kill lsphp workers by name, never by command line
- fixed test case on circleci
- feat: migrate servers, another drill
- feat: reload ols properly when import websites
- feat: server 3 off-shore storages, tested on debian and almalinux
- feat: off-store backup now set as three
- feat: running the info showing firewall port list now asynchronously
- feat: now the settings page will help user configure the backup and off-server delete rentention
- feat: backup differential using tar
- feat: backup incremental using tar
- chore: replace native windows modal which is urgly by Tabler's modal
## v0.9.49 (2026-11-26)

- fixed: test case regarding logrotate on github action when it does not run as root
- feat: setting SETlinux in permissive mode by defaul on Alma/Rocky
- feat: import huge website ~ 10 GB tested, worked
- feat: import whole VPS done, tested
- feat: migrate -> import single or multiple sites from remote server
## v0.9.48 (2026-11-23)

- feat: replace repo when downloadig mariadb running on github action
## v0.9.45 (2026-11-17)

- feat: update rescue token root, change location
- refactor: clean up old way to rotate rescue token
- feat: rescure-token now apply to SSH key also
- fixed edge cases relating to enforce storage when server restart
- fixed deleting users also remove files
- fixed : error on CICD as the code takes out the port of CICD
- feat: ssh key hardening
- feat: remove option Reverse-Proxy if the plan does not include
- feat: storage limit drill completed
## v0.9.44 (2026-11-15)

- feat: enforce storage limitation, phrase 2 drill done
- feat: enforce storage limit - pharse 1 verified
- feat: storage plan phrase 1
- fixed: circleci test need systemd which is not available there
- fixed: check space for importing sql dont work before there is backup
## v0.9.43 (2026-11-12)

- Feat: remove the old database, let schemma.sql the source of truth
- feat: wordpress-toolkit clone and stagging page
- fixed : creating first client need email
- feat: tweak wordy in backup-offsite
- feat: completing drilling on alamlinux regarding wordpress toolkit-phrase 1
## v0.9.42 (2026-11-08)

- feat: wordpress toolkit
- feat: installing php85 by default for fresh vps
## v0.9.41 (2026-11-06)

- feat: modal showing hints when editing wp-config, might be blocked by cloudflare
- feat: replace confirm popup~which is ugly obviously~by Tabler's modal
- feat: change the agent to Kiwipanel-version when downloading wordpress zip
- fixed - added full path for commmand when install on almmalinux
## v0.9.40 (2026-11-04)

- fixed test fail mariadb on debian fammily
## v0.9.38 (2026-10-15)

- Schedule backup
- restore database cross websites
## v0.9.37 (2026-10-13)

- feat: website restore using old database
- feat: restore db when deleting website
## v0.9.36 (2026-10-12)

- feat restore database
- feat: delete a database
- feat: website-database relationship
- feat: showing relation between database and website
- docs: record live VPS verification of database-at-provision
## v0.9.35 (2026-10-11)

- fixed: showing proper steps when provisioning website
- fixed testing race on circleci
- feat: creating database when provisioning website
- feat: tweak mariadb ui
## v0.9.34 (2026-10-08)

- feat: force circleCI to use particular sqlc lib version
- feat: tweaking database manager UI
- fixed diagnostic test on CircleCI
- fixed: cannot create new database given frontend cause
- feat: re-design layout for mariadb pages
## v0.9.33 (2026-10-07)

- fixed: test case on circleci
- fixed: mariadb expose password
- feat: MariaDB management module with agent-backed privileged administration
- feat: not implemeting pinning ols
## v0.9.32 (2026-10-04)

- feat: pinning openlitespeed phrase 1
- fixed missing testing file of mariadb
- fixed: updating lsphp manually
## v0.9.31 (2026-10-02)

- fixed golangci
- feat: updating lsphp ui
## v0.9.30 (2026-09-30)

- fixed: wrong path of lsphp
## v0.9.29 (2026-09-30)

- fixed testing, color schema on update page
## v0.9.28 (2026-09-30)

- feat: update php manually
## v0.9.27 (2026-09-29)

- feat: update lsphp manually
- feat: fixed correct status when updating
## v0.9.26 (2026-09-28)

- fixed mariadb
## v0.9.22 (2026-09-27)

- feat: pin mariadb from updating
- fixed: health page does not show icon for mariadb
- fixed: showing the verification badge in the update page
## v0.9.21 (2026-09-26)

- feat: check ssl orphans for health check
- fixed test case regarding mariadb
- feat: authenticate mariadb
- feat: added to health checking info about EOL of software such as php or mariadb
- feat: implementing the final state showing in the update
- feat: added to the health checking info about Release Verfification
## v0.9.20 (2026-09-24)

- feat: update boundary verification
## v0.9.19 (2026-09-23)

- fixed: prevent testing fail on circleCI relating to provisioning
- fixed: test case requires root will fail
- feat: added health -> check provenance
## v0.9.18 (2026-09-22)

- feat: signed binary when updating, a must for security
- fixed: updating does not show complete button when done
## v0.9.17 (2026-09-20)

- feat: readiness to upgrade
- refrator: update testing cases for instaltion validation
- feat: add test case for instalation validation
- fixed golangci
- feat: remove lint-go in CircleCI
- fixed formating cirlceci
- feat: removing ss that stop running on circleCI
- fixed circleci add more time eout
- fixed circleCI
- feat: add more work-flow in circleci
## v0.9.16 (2026-09-19)

- fixed: checking port
- feat: added security boundary check
## v0.9.15 (2026-09-18)

- fixed the health check showing correct process name
## v0.9.14 (2026-09-18)

- fixed: auto update
## v0.9.13 (2026-09-18)

- Merge pull request #165 from kiwipanel/release/v0.9
- fixed: cannot update given the wrong json schema
## v0.9.11 (2026-09-18)

- feat: validating zip file when extracting to prevent malicious if any
- feat: correcting the status when checking the port, true if they are occupied with proper process
- fixed: checking owner of opt/kiwipanel permission
- fixed - wrapper CLI using root instead of kiwipanel user
## v0.9.10 (2026-09-17)

- feat: setting boudary for opt/kiwipanel folder
## v0.9.09 (2026-09-17)

- fixed test case as we update systemd file
- fixed: installing error relating to systemd
## v0.9.08 (2026-09-17)

- feat: security - ensuring the update flow safely
- feat: add comprehensive checksum, validation when installing
## v0.9.07 (2026-09-16)

- feat: harness installation
- feat: add useful info to user when running kiwipaneel update via cli
## v0.9.06 (2026-09-16)

- feat: added Makefile command to test mariadb-pty
- fixed: found and fix the rooted cause that frozen mariadb when installing
- fixed: now the button when updating is no longer frozen
## v0.9.05 (2026-09-16)

- fixed github action relating to mariadb
- fixed mariadb on debian, ubuntu
- fixed error when running test on Github Action
## v0.9.03 (2026-09-15)

- feat: clean up messy docs
- feat: increasing time to 900 when installing Mariadb to prevent frozen state
- feat: fixed upgrading frozen
## v0.9.02 (2026-09-14)

- fixed installinng mariadb on debian amd
- feat: using local scripts rather than cdn
## v0.9.01 (2026-09-13)

- fixed: provision website dont require php-runtimes
## v0.8.99 (2026-09-13)

- fixed test failure in circleCI
- fixed - fail test via circleci
- feat: update Go version
- feat: add circleci
- feat: fixed rocky9
- feat: added install test via docker
- feat: add verify to test further operation
- fixed: provision vhost
- feat: setting shutdown to less than 30 seconds
## v0.8.98 (2026-09-10)

- feat: creating user the quick way
- fixed: cannot create public_html folder and setting proper permission: caused by user permission, now use agent run as root
- feat: stop installing on a vps that Kiwipanel is there.
## v0.8.97 (2026-09-10)

- feat: setting docker locally for testing insstalliation
## v0.8.96 (2026-09-10)

- feat: remove golang when installing mariadb
## v0.8.95 (2026-09-09)

- feat: test mariadb on distros: ubuntu, alma, rocky, debian
## v0.8.92 (2026-09-09)

- fixed mariadb checking
## v0.8.91 (2026-09-09)

- fixed mariadb
- Rl 0.8.9
## v0.8.9 (2026-09-07)

- fixed: mariadb
- Fixed: always get latest release version
- Release 0.8.8
## v0.8.8 (2026-09-07)

- fixed: installing mariadb on debian 13
- fixed: wrong checksum of scafolder
- release 8.0.7
## v0.8.7 (2026-09-07)

- fixed: missing mariadb-platform
- feat: installing mariadb using golang
- fix(install): isolate installer state from service-account ownership
- release 0.8.6
## v0.8.6 (2026-09-04)

- fixed: when running release CI does not trigger install repo
- Merge pull request #164 from kiwipanel/feature/site
- fixed golang quality as suggested by CI
- feat: using rotated csrf key
- fixed ci given os incompatibility
- fixed CI failure
- feat: harness and improve security
- feat: p0 hardening
- fixed: installing mariabd on almalinux 10
- fixed firewall on almalinux 10
- Release 0.8.5
## v0.8.6 (2026-09-04)

- Merge pull request #164 from kiwipanel/feature/site
- fixed golang quality as suggested by CI
- feat: using rotated csrf key
- fixed ci given os incompatibility
- fixed CI failure
- feat: harness and improve security
- feat: p0 hardening
- fixed: installing mariabd on almalinux 10
- fixed firewall on almalinux 10
- Release 0.8.5
## v0.8.6 (2026-09-04)

- Merge pull request #164 from kiwipanel/feature/site
- fixed golang quality as suggested by CI
- feat: using rotated csrf key
- fixed ci given os incompatibility
- fixed CI failure
- feat: harness and improve security
- feat: p0 hardening
- fixed: installing mariabd on almalinux 10
- fixed firewall on almalinux 10
- Release 0.8.5
## v0.8.5 (2026-08-27)

- Merge pull request #163 from kiwipanel/feature/server
- fix vulnerable dependecies
- feat: upgrade dependencies
- fix firewall installation on almalinux10
- feat: add deviceallow for terminal
- fix-audit log on ubuntu
- feat: reset admin password or creating first admin via cli
- feat: avoiding colision when linux has the same/existing UID number
- fix: showing ssl correctly
- feat: htaccess-double-check
- feat: refactor proxy setting web:
- feat: proxy_web
- feat: htaccess, proxy-web
- fix missing js variable
- feat: clean you server
## v0.8.3 (2026-04-18)

- release v0.8.2
- Merge pull request #161 from kiwipanel/feature/backup-security
- update version
- feat: add flexible layouts for process, fail2ban and audit
- feat: delete backup now that works
- test: added test case for backup
- fix scheduled tests
- feat: backup tracking, added security measure
## v0.8.2 (2026-04-18)

- feat: refactor backup
- release v0.8.1
## v0.8.1 (2026-04-17)

- feat: update database schema, update version
- Merge pull request #159 from kiwipanel/feature/backup
- feat: add recidive to fail2ban
- feat: install fail2ban, add the scrollbar to audilot
- feat: installing fail2ban
- fix code quality-context scope
- feat: backup locally
- release v0.8.0
## v0.8.0 (2026-04-17)

- Merge pull request #157 from kiwipanel/feature/setting
- fix test
- feat: cron
- feat: network_storage_process
- feat: Sysctl Curated Tuning
- update readme
- chore: fmt
- feat: reduce time loading to setting/server
- fix test case
- feat: fail2ban
- feat: hardening
- feat: firewall
- feat: implementing update system
- feat: setting timezone, swap for vps
- fix golangci-lint
- fix fmt
- feat: setting-> server page
- Merge pull request #155 from kiwipanel/feature/global
- feat: render beautifully phpinfo()
- fix context-watchdog
- feat: saving new php setting will update automatically
- Merge pull request #154 from kiwipanel/feature/php
- feat: calculate amount of opcache based on sites per php version
- feat: setting a looser opcache
- fix test case php setting
- feat: setting opcache with threshold
- fix: the hyperlink when configure
- feat: showing alert when setting opcache memory wrong
- feat: auto-fix php error or show error
- feat: self-restart php
- feat: self-healing php
- fix: watchdog php correctly
- feat: using agent to read php log
- feat: watch detect php
- release v0.7.9
## v0.7.9

- update db
- Merge pull request #153 from kiwipanel/feature/watching
- feat: php log globally
- feat: update the heal-watching, reduce the inteval to 10 seconds
- feat: new sql schema
- fix: showing disk type
- feat: reset uptime
- feat: tweak watch
- feat: add test cases for watching feature
- release v0.7.8
## v0.7.8

- Merge pull request #152 from kiwipanel/feature/setting
- feat: add the service health
- Merge pull request #150 from kiwipanel/feature/phpset
- chore: formating
- feat: add more info to the dashboard
- fix test case
- feat: add health check and self-fix
- feat: add self-healing
- fix - setting opache
- release v0.7.7
## v0.7.7

- Merge pull request #148 from kiwipanel/feature/watch
- feat: update readme about the self-healing feature
- feat: added self-heal system using systemd
- feat: remove option to set opache value
- test: fix test
- fix: setting opache memory globally, not each site
- feat: remove notification, clean up recent activity
- feat: tracking editing profile
- hotfix: release on public should be identical to the private one
- release v0.7.6
## v0.7.6

- Merge pull request #147 from kiwipanel/feature/site 
- version v0.7.6
- test: added thorough test cases for logging: 
- fix: httpauth now work even the location is not created 
- feat: tracking user events in the /events route
- update install 
- Merge pull request #146 from kiwipanel/feature/settings 
- feat: update readme.md 
- fix: the route for re-activating website should be POST 
- feat: update the recent activities menu 
- feat: update the security audit 
- feat: show cursor when selecting log file 
- feat: setting chroot as enabled by default 
- release v0.7.5 

## v0.7.5
  - Merge pull request from kiwipanel/feature/passcode
  - fix golangci - G120, G122
  - fix golangci (1b1f5cb)
  - feat: add new testing tools
  - feat: update the metric with more info, update workflow
  - feat: add more metric info
  - update schema (1a01f25)
  - feat: add the schema sql for license
  - release v0.7.4
