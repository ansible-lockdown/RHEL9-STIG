# RHEL9STIG

## Based on STIG V2R9 - 2026 December - Remote syslog forwarder fix, community issue fixes

- **RHEL-09-652055 wrote a forwarder to the role's placeholder log server, and the forwarder never
  loaded.** With the rule on, the task wrote `/etc/rsyslog.d/remote_log_server.conf` targeting the
  default `10.10.10.10` port 9999 with peer `central.example.net`, whether or not a log server was
  configured. The RainerScript template also passed the legacy `@@` prefix as omfwd's `protocol`
  and spelled the queue size `que.size`; rsyslog rejects both (`invalid protocol "@@"`, `parameter
  'que.size' not known`) and drops the action. `rhel9stig_rsyslog_remote_server_ip` now defaults
  to empty: the task then writes nothing and raises a warning, and it removes the placeholder
  forwarder (a `remote_log_server.conf` targeting `10.10.10.10`, and the legacy
  `*.* @@10.10.10.10:9999` line) that earlier releases wrote. A file pointing anywhere else is left
  alone. When the address is set, the template uses `protocol="tcp"` and `queue.size`, and both
  forms now restart rsyslog. On Rocky 9 the old task wrote the placeholder and `rsyslogd -N1`
  reported both errors; the new task removed it from a host hardened by the old release, wrote a
  forwarder that `rsyslogd -N1` accepts when a server is set, and a second run changed nothing

- **Check mode stopped at RHEL-09-653085, and five audit log controls changed the wrong thing.**
  The prelim task that reads `log_file` from `auditd.conf` did not run in check mode, so
  RHEL-09-653085 was handed an empty path and failed with `file () is absent, cannot continue`; it
  now runs in check mode, reads `log_file` with any spacing around `=` (falling back to the auditd
  default `/var/log/audit/audit.log`), and also runs for RHEL-09-653030 and RHEL-09-653080, which
  use the path. RHEL-09-653070 and RHEL-09-653075 rewrote `overflow_action` (copied from
  RHEL-09-653065) instead of setting `action_mail_acct` and `local_events`; they now set those from
  `rhel9stig_audit_conf_action_mail_acct` and `rhel9stig_audit_conf_local_events`, which no task
  read before. RHEL-09-653080 set the log group on the log directory, not the log; RHEL-09-653085
  set the owner on the log, not its directory; RHEL-09-653090 set the mode of `audit.log` only,
  leaving rotated logs and the user execute bit alone. Each now targets what its check text names,
  and 653090 sets every file in the log directory to 0600 or less. On Rocky 9 with the five rules
  planted out of compliance, the old tasks left all five failing the audit; the new ones fixed all
  five, check mode wrote nothing, and a second run changed none of them

- **The GPG check controls missed indented and spaced lines and skipped repositories with no
  `gpgcheck` (public issue 209).** RHEL-09-214015 and RHEL-09-214020 matched `gpgcheck` and
  `localpkg_gpgcheck` only at the start of a line, so an indented `gpgcheck=0` was left in place
  beside the line the task wrote, and an enabled line written with spaces was rewritten.
  RHEL-09-214025 searched only repository files that already contained the word `gpgcheck`, and its
  pattern missed indented lines, so a repository section with no `gpgcheck` line, or an indented
  `gpgcheck = 0`, stayed unverified. Each control now sets every active line that is not `1` to `1`
  at any indentation, adds the key where it is missing (to `[main]`, or to each repository section),
  and leaves enabled lines as they are. On Rocky 9 with those lines planted, the old tasks left
  RHEL-09-214015 and RHEL-09-214025 failing the audit; the new ones fixed all three, check mode
  wrote nothing, and a second run changed none of them

- **RHEL-09-432015 wrote `timestamp_timeout` into every sudoers file, which the check text calls a
  finding.** The task added `Defaults timestamp_timeout=0` to `/etc/sudoers` and to each file in
  `/etc/sudoers.d`, but the check fails when the setting is returned from more than one file; it
  also added the line again on every run to files another agent regenerates, such as a cloud guest
  agent's sudoers file. It now sets `Defaults timestamp_timeout=0` in `/etc/sudoers` only, removes
  `timestamp_timeout` from the files in `/etc/sudoers.d` and from combined `Defaults` lines, and
  checks each edited file with `visudo -cf` before writing it. On Rocky 9 the old task left the
  setting in three files, failing the audit, and wrote it back after the guest agent file was
  regenerated; the new one left it only in `/etc/sudoers`, passed the audit, kept `env_reset` on a
  combined line, check mode wrote nothing, and a second run and a regenerated agent file changed
  nothing

- **RHEL-09-271090 never updated the dconf databases.** The task ran `echo` with `changed_when:
  false` and relied on notifying the `Update_dconf` handler, which a task that never reports a
  change cannot do. It now finds each database under `/etc/dconf/db` that is older than its
  keyfiles, as the check text does, and runs `dconf update` only then. On Rocky 9 with a keyfile
  newer than its database the old task left the database stale; the new one updated it, and a second
  run changed nothing

- **Task labels now match what each task does (public issue 210).** 22 tasks or blocks labeled
  PATCH, and eleven tasks inside them, only audited or warned, for example RHEL-09-231200,
  RHEL-09-231010 to RHEL-09-231035, RHEL-09-232195 to RHEL-09-232255, and RHEL-09-255064 to
  RHEL-09-255075. They are now labeled AUDIT, or WARN where they only warn, as are the two warning
  tasks inside RHEL-09-251040. Four tasks labeled WARN changed the host (RHEL-09-215035 disabling
  EPEL, RHEL-09-611080 setting the minimum password age, and the two RHEL-09-672020 crypto policy
  repairs) and are now labeled PATCH. Only the label in each task name changed

- **RHEL-09-214035 wrote `clean_requirements_on_remove=1`, which this release's check text calls a
  finding.** The check text accepts only `True`, and RHEL 9 ships
  `clean_requirements_on_remove=True`, which the task replaced with `=1`. The task now writes
  `clean_requirements_on_remove=True`. On Rocky 9 the old task changed the stock line to `=1` and
  failed the audit; the new one left it as shipped and passed, and a second run changed nothing

- **`defaults/main/main.yml` is laid out by task file, and every setting is described.** After the
  role-wide sections (metadata, scope and risk, host environment, run behavior, audit), there is one
  section per task file in the order `tasks/main.yml` runs them. Each lists its rule toggles in task
  order, then the settings that file reads, each with what it sets and the STIG limit where there is
  one. Nine toggles that sat under the wrong CAT heading, such as RHEL-09-215105 and RHEL-09-255064,
  now sit with their CAT I tasks. No variable is renamed, and apart from the two fixes below no
  value changes; a parsed comparison of the old and new files confirms it, and the audit bridge
  renders the same output from both

- **The audit bridge rendered the firewall interface one character per line, and a few defaults were
  dead or empty.** `lockdown_audit.yml.j2` looped over `rhel9stig_custom_firewall.interface`, which
  is a single interface name, so `en0` became the list `e`, `n`, `0`; it now accepts a name or a
  list. The same template printed the value of RHEL-09-211010 into a comment.
  `change_requires_reboot` is removed from defaults; its default is in `vars/main.yml`, so the copy
  was never read, and `rhel9stig_additional_fips_crypto_subpolicies_list` defaults to an empty list
  instead of null, which `tasks/prelim.yml` could not join when the subpolicies were enabled.
  Comments in `defaults/main/audit.yml` and the molecule scenarios that named variables or files
  that no longer exist are corrected, and the QuickStart no longer says only `--extra-vars` can
  override the audit branch

- **RHEL-09-611145 broke sudo for every user, root included.** The control cut `pam_succeed_if` and
  everything after its first character out of each matching line in `/etc/pam.d/sudo`, leaving lines
  such as `auth sufficient .`, so sudo stopped with "unable to initialize PAM: Critical error -
  immediate abort", and it changed only one line per run. **A host that ran the old task has broken
  sudo until this version runs.** The control now removes every `pam_succeed_if` line, and also any
  line an earlier run left ending in a bare `.` where the module name should be. On a file planted
  with the old task's output, sudo works again for root and a planted user, the audit passes, and a
  second run changes nothing (addresses ansible-lockdown/RHEL9-STIG#224; thank you @karlg100)

- **RHEL-09-611170 commented out its own setting on the second run.** The discovery filtered `grep`
  output with `grep -v "^#"`, which never matched the `file:line` records, so the second run
  commented out the `certificate_verification` line the first run had written, the third run made it
  `##`, and the value was never restored. The control now comments out active
  `certificate_verification` lines in `sssd.conf` and `conf.d` except
  `/etc/sssd/conf.d/certificate_verification.conf`, and sets `ocsp_dgst=sha512` in `[sssd]` there
  with root ownership and `u-x,go-rwx`. On a host with conflicting values the setting is fixed,
  `sssctl config-check` passes, sssd starts, and runs 2 and 3 change nothing, even after an sssd
  restart (addresses ansible-lockdown/RHEL9-STIG#244; thank you @karlg100)

- **RHEL-09-611165 never added `pam_cert_auth`, and stopped the play when `sssd.conf` was missing.**
  The task only rewrote an existing `pam_cert_auth = false` line, so an absent option stayed absent,
  and a host without `/etc/sssd/sssd.conf` failed with "Destination does not exist". The control now
  sets `pam_cert_auth = True` in the `[pam]` section of `/etc/sssd/sssd.conf`, sets root:root and
  `u-x,go-rwx` (a stricter mode is kept), and restarts sssd. When the file is missing it warns and
  creates nothing. sssd starts, `sssctl config-check` passes, the audit passes, and a second run
  changes nothing (addresses ansible-lockdown/RHEL9-STIG#230; thank you @karlg100)

- **RHEL-09-671025 did nothing when `password-auth` had no `pam_unix` password line.** The repair
  matched a `pam_pwquality ... sha512<digit>` line that never exists, so no line was added. The
  control now inserts `password sufficient pam_unix.so sha512 shadow use_authtok` before
  `pam_deny.so`, or at the end of the file when there is no `pam_deny` line, and its discovery also
  runs in check mode. On a planted file the audit passes and a second run changes nothing; a stock
  file is left untouched (addresses ansible-lockdown/RHEL9-STIG#229; thank you @karlg100)

- **RHEL-09-611135 wrote `crypt_style` to a new `[default]` section and left `[defaults]`
  unchanged.** The task used `section: 'default'`, so a host with `crypt_style = md5` in
  `[defaults]` (the section the check text names) kept md5. It also created `/etc/libuser.conf` on
  hosts without libuser. The task now sets `crypt_style = sha512` in `[defaults]` and removes
  `crypt_style` from the stray `[default]` section earlier releases wrote. When libuser is not
  installed it raises a warning instead of creating the file, because the V2R9 check text has no Not
  Applicable note. On Rocky 9 with md5 planted, the new task fixed `[defaults]`, removed the stray
  line, changed nothing on a second run, and the audit went from FAIL to PASS (addresses
  ansible-lockdown/RHEL9-STIG#218; thank you @karlg100)

- **RHEL-09-411100 failed the play when it found an account other than root with UID 0.** The awk
  discovery exited with the number of matches, so one extra account gave rc 1 and a fatal error
  instead of the warning. An unused copy in the prelim tasks did the same on untagged runs and under
  `--tags users`. The control now lists the accounts with `awk` through `argv` and no exit count,
  and the prelim copy is gone. With `extra-root` at UID 0 on Rocky 9, the new role warned with the
  account name and finished, and the audit reports FAIL until the account is removed (addresses
  ansible-lockdown/RHEL9-STIG#219; thank you @karlg100)

- **RHEL-09-411050 changed `INACTIVE` only when it read -1, so 90, 120 or a missing line stayed
  noncompliant.** The task now reads the last active `INACTIVE` in `/etc/default/useradd` and sets
  it to `rhel9stig_user_inactive_days` when the value is missing, negative, not a number or above
  it; a stricter value from 0 to 35 is kept. It writes the line with `lineinfile`, so a duplicate
  earlier line no longer hides the change. On Rocky 9 the new task set 35 from 90, 120, 36, -1, abc,
  a commented line and a duplicate pair, kept 0, 7 and 35, changed nothing on a second run, and the
  audit went from FAIL to PASS (addresses ansible-lockdown/RHEL9-STIG#220; thank you @karlg100)

- **RHEL-09-611155 stopped the play when two or more accounts had an empty password, and `--tags
  RHEL-09-611155` skipped the rule.** Its prelim discovery exited with the number of accounts,
  allowed only 0 or 1, and carried only the `passwords` tag. The control now reads the names of
  accounts with an empty password field from `/etc/shadow` in its own block, names the accounts in
  its warning, and locks them only when `rhel9stig_disruption_high` is true; the prelim task is
  gone. With two empty-password accounts on Rocky 9, the new role locked both, changed nothing on a
  second run, and the audit went from FAIL to PASS (addresses ansible-lockdown/RHEL9-STIG#223; thank
  you @karlg100)

- **RHEL-09-411110 compared user names instead of group IDs, so it never reported a duplicate GID.**
  It read field 1 of `getent passwd`. The control now reads the local group database (`getent` with
  `service: files`), lists every GID that more than one group shares, and names those groups in the
  warning. With GID 10 and GID 24001 each shared on Rocky 9, the new task warned with both GIDs and
  all four group names, matching the audit's FAIL, and stayed silent once the duplicates were
  removed (addresses ansible-lockdown/RHEL9-STIG#227; thank you @karlg100)

- **RHEL-09-611080 never changed an account and warned on every host.** The patch task tested `item
  in prelim_interactive_users`, the keys of a registered result, so it skipped every account, and
  discovery counted system accounts, which RHEL 9 ships with a minimum of 0. The control now acts on
  interactive accounts and root, skips system accounts as the check text does, sets the minimum with
  the `user` module, and its discovery also runs in check mode. On Rocky 9 the new task set
  interactive accounts to 1, left system accounts alone, raised no warning on a clean host, and the
  audit went from FAIL to PASS (addresses ansible-lockdown/RHEL9-STIG#248; thank you @karlg100)

- **RHEL-09-411010 raised a stricter `PASS_MAX_DAYS` to 60, and RHEL-09-411015 skipped accounts
  whose maximum was empty, -1 or 0.** RHEL-09-411010 now keeps an active value from 1 to
  `rhel9stig_pass_max_days` and writes 60 only when the setting is missing, 0, negative, not a
  number or above it. RHEL-09-411015 now also selects accounts with a maximum of 0 or below or
  empty, as the check text's second command does, and no longer skips locked accounts; it now covers
  root, and still skips the connecting user and accounts outside `UID_MIN` to `UID_MAX`. On Rocky 9
  the new role kept 30, set the empty, -1, 0, 99999 and locked accounts to 60, changed nothing on a
  second run, and both audits passed (addresses ansible-lockdown/RHEL9-STIG#254; thank you
  @karlg100)

- **The password quality controls missed compact and absent settings, and lowered stricter ones.**
  RHEL-09-611065, RHEL-09-611070, RHEL-09-611100, RHEL-09-611105, RHEL-09-611110 and RHEL-09-611115
  matched only `key =` with a space and could never add a missing key, so `lcredit=0` stayed in
  force; RHEL-09-611105, RHEL-09-611110 and RHEL-09-611115 also failed the play when run alone.
  RHEL-09-611060, RHEL-09-611090 and RHEL-09-611120 to RHEL-09-611130 had the same insert gap. Each
  control now sets its own line in `/etc/security/pwquality.conf` and leaves a value that is already
  as strict or stricter, such as `difok = 12` or `lcredit = -2`, and comments alone. Absent, compact
  and stricter plants now pass the audit, and a weaker value in `pwquality.conf.d` is overridden by
  the main file (addresses ansible-lockdown/RHEL9-STIG#255, ansible-lockdown/RHEL9-STIG#256 and
  ansible-lockdown/RHEL9-STIG#257; thank you @karlg100)

- **RHEL-09-255064, RHEL-09-255065, RHEL-09-255070 and RHEL-09-255075 never repaired the SSH crypto
  policy.** When the backend held algorithms outside the DoD list, the task that should trigger the
  reinstall handler was a `debug`, which never reports a change, so the handler never ran. The four
  tasks now report a change, so a host on the DEFAULT policy is set to FIPS in one run and the audit
  passes; a second run changes nothing (addresses ansible-lockdown/RHEL9-STIG#243; thank you
  @karlg100)

- **Setting `rhel9stig_system_uses_ipv6` had no effect.** The variable and its guard on
  RHEL-09-254010 to RHEL-09-254040 had been removed, so the IPv6 kernel parameter controls ran even
  when it was set to false. The variable is back with a default of `true`, which keeps the current
  behavior; with `false` the seven controls are skipped, and the role warns when IPv6 is still
  enabled on the host. With `false` no IPv6 sysctl file was written and the warning was raised; with
  the default the audit passes all seven (addresses ansible-lockdown/RHEL9-STIG#252; thank you
  @karlg100)

- **RHEL-09-432025 left `!authenticate` in place.** The task removed only a line consisting of
  `!authenticate` alone, which is not valid sudoers, so `Defaults !authenticate`, `Defaults
  env_reset, !authenticate, timestamp_timeout=5` and scoped forms such as `Defaults:root
  !authenticate` all survived. The control now removes every `!authenticate` from active `Defaults`
  lines in `/etc/sudoers` and the included drop-ins, drops a line left with no settings, leaves
  comments alone and checks each file with `visudo -cf` before writing it. With those lines planted,
  `visudo -c` still passes and the audit now passes (addresses ansible-lockdown/RHEL9-STIG#235;
  thank you @karlg100)

- **RHEL-09-232040 and RHEL-09-255115 left cron and sshd package files with a drifted owner, group
  or mode.** They only cleared bits on a fixed list, so a mode stricter than packaged, an owner
  change, or any file not on the list (such as `/etc/sysconfig/crond` at 0666) stayed a finding.
  Both now run the check text's `rpm --verify` filter on `cronie`/`crontabs` and `openssh-server`.
  When owner, group or mode differ, they run `rpm --setugids` then `rpm --setperms`, verify again,
  and warn on anything left, naming `dnf reinstall` as the manual step. On Rocky 9, planted drift on
  six files was restored to packaged values, the audit went from FAIL to PASS, and a second run
  changed nothing (addresses ansible-lockdown/RHEL9-STIG#217; thank you @karlg100)

- **RHEL-09-232250 and RHEL-09-232255 missed files without a valid group or owner, and could fail
  the play.** They read only the first filesystem's `find` output and warned only when it held two
  or more paths; when that first mount was a skipped bind mount the play failed with "object of type
  'dict' has no attribute 'stdout_lines'". They now gather the findings from every local filesystem,
  remove duplicates, and warn on any finding. On Rocky 9 with a clean first filesystem and a single
  orphan file on a second one, the old tasks failed and the new ones named the file (addresses
  ansible-lockdown/RHEL9-STIG#228; thank you @karlg100)

- **RHEL-09-232015 and RHEL-09-232020 failed the play instead of fixing writable library directories
  and files.** Their discovery ran `ls -l` and kept the last field, which returned child names, `0`
  from `total 0`, or a relative symlink target, so the fix task failed with "file (...) is absent";
  232015 also set no mode, and 232020 added owner-execute. Discovery now runs the check text's
  `find` commands directly (232020 limited to `*.so*` as its check text is), and both remove group
  and world write only. On Rocky 9 a 0777 library directory became 0755 and a 0666 `.so` file became
  0644, the audits went from FAIL to PASS, and a second run changed nothing (addresses
  ansible-lockdown/RHEL9-STIG#236; thank you @karlg100)

- **RHEL-09-232215 checked the owner instead of the group and warned with file names.** It searched
  for directories with `-uid +1000` and listed their contents, so a library directory owned by group
  `stiggrp` was missed and files inside a user-owned directory were reported instead. It now runs
  the check text's `find ... ! -group root -type d` and warns with the group and path of each
  directory for review against the required system accounts. On Rocky 9 the old task warned
  `['libown.so', 'libown.so']`; the new one names `stiggrp /usr/lib/stig-grp` and `stigsys
  /usr/lib/stig-sys` (addresses ansible-lockdown/RHEL9-STIG#237; thank you @karlg100)

- **RHEL-09-252070 and RHEL-09-252075 never found or removed `shosts.equiv` and `.shosts` files
  below `/`.** Their search looked only in `/` itself, and the removal passed the whole find result
  as the path; 252075 also warned whenever it ran. Both now search the whole tree, hidden
  directories included, as the check text's `find / -name` does, remove each found file by its path,
  and 252075 warns only when it finds a file. On Rocky 9 the old tasks left all four planted trust
  files; the new ones removed them, the audits went from FAIL to PASS, and a second run changed
  nothing (addresses ansible-lockdown/RHEL9-STIG#225; thank you @karlg100)

- **RHEL-09-231095 and RHEL-09-231100 rewrote the /boot line in /etc/fstab from live mount facts, so
  each run dropped the other control's option and reset the source, defaults and dump/pass fields.**
  A planted `UUID=<real> /boot ext4 defaults 1 2` became `UUID=N/A /boot ext4
  rw,relatime,nodev,nosuid 0 0` and changed again on every run. Each control now edits the existing
  /boot line in place and adds only its own option, keeping the source, type and dump/pass fields.
  231100 no longer adds `nodev`. The same plant now gives `defaults,nodev,nosuid 1 2`, the second
  run changes nothing, and after a remount the 231095 and 231100 audits pass (addresses
  ansible-lockdown/RHEL9-STIG#212; thank you @karlg100)

- **RHEL-09-651010 reported a change on every run and failed the play when AIDE found both added and
  removed files.** An `echo` task marked changed notified the database handler every run, the `aide
  --check` handler was always changed, and it accepted only rc 0, 1, 4, 5 and 7, although AIDE's rc
  is a bitmask (rc 3 failed the play). The handler is now notified only when the package is
  installed, the database is missing or `rhel9stig_aide_db_recreate` is set. The weekly age-based
  rebuild and `rhel9stig_aide_db_file_age` are removed. The check accepts rc 0 to 7 without
  reporting a change, and its warning now reaches the warning summary. Second runs report no AIDE
  change; with rc 3 planted the old handler failed and the new one warns (addresses
  ansible-lockdown/RHEL9-STIG#213; thank you @karlg100)

- **RHEL-09-651015 wrote a crontab line into /etc/cron.daily/aide, which run-parts never executes,
  so the daily AIDE check never ran.** The file was a 0644 crontab entry, and run-parts runs only
  executable scripts. `rhel9stig_aide_cron_file` now defaults to `/etc/cron.d/aide`, the old entry
  in /etc/cron.daily/aide is removed (the file goes with it when it was the only entry), and the
  unused `rhel9stig_aide_cron_day` is now applied. The audit variables file no longer writes
  `rhel9stig_aide_cron_file`, `rhel9stig_aide_cron` or `rhel9stig_postfix_client_conf`, which the
  audit no longer reads. On the state the old code produced, the 651015 audit failed; after the fix
  it passes and a second run changes nothing (addresses ansible-lockdown/RHEL9-STIG#234; thank you
  @karlg100)

- **RHEL-09-653110 left /etc/audit/audit.rules and a newly templated rules file at 0640.** The
  control runs before the audit rules template and the augenrules handler, and augenrules sets
  audit.rules to 0640 whenever it rewrites it. The template also created
  /etc/audit/rules.d/audit.rules at 0640. The template now uses `u-x,go-rwx`, and a handler after
  augenrules removes group and other access from audit.rules. V2R9 checks every file in
  /etc/audit/rules.d, so the rules discovery now includes files without a `.rules` suffix. On a
  planted 0640 state the 653110 audit failed after the old code and passes after the fix, and a
  second run changes nothing (addresses ansible-lockdown/RHEL9-STIG#214; thank you @karlg100)

- **RHEL-09-213110 ran `grubby --remove-args=noexec` on every run, never flagged a reboot, and did
  nothing in check mode.** It depended on dmesg text that rotates out of the ring buffer. The
  control now follows the check text: it removes a `noexec` kernel argument only when `grubby
  --info=ALL` shows one, notifies the reboot handler, and warns when the CPU does not report the NX
  flag; its discovery now also runs in check mode. With `noexec=off` planted, the 213110 audit
  failed; after the fix the argument is gone, `noexec32=off` is kept, the audit passes and a second
  run changes nothing (addresses ansible-lockdown/RHEL9-STIG#215; thank you @karlg100)

- **RHEL-09-231110, 231115 and 231120 skipped a normal tmpfs /dev/shm, overwrote each other's fstab
  options, and never applied the options to the running mount.** Mount facts drop a `tmpfs` source,
  so the role warned "no /dev/shm mount", and each task rebuilt the fstab entry from the same live
  options. One task now reads /dev/shm with `findmnt`, writes a single fstab entry carrying every
  enabled option, and remounts /dev/shm whenever the live mount lacks one, even if fstab was already
  right. With `exec,dev,suid` planted, the old code skipped all three; the fix sets fstab and the
  live mount to nodev, noexec and nosuid, a second run changes nothing, and the 231110, 231115 and
  231120 audits go from fail to pass (addresses ansible-lockdown/RHEL9-STIG#250; thank you
  @karlg100)

- **RHEL-09-291025 set `AuditBackend=LinuxAudit` but left a running USBGuard daemon on its old
  backend, and failed the play when the daemon config was absent.** The edit notified nothing,
  matched commented lines, and the existing handler would have started a stopped daemon. The control
  now skips a missing config, edits only an uncommented `AuditBackend` line, and restarts USBGuard
  only when it is already running. On a running daemon the PID now changes after the edit and stays
  the same on a second run, and a stopped daemon stays stopped (addresses
  ansible-lockdown/RHEL9-STIG#253; thank you @karlg100)

- **RHEL-09-271040 left automatic GUI login enabled.** `insertafter: '[daemon]'` was read as a regex
  character class, so `AutomaticLoginEnable=false` was appended at the end of
  `/etc/gdm/custom.conf`, after `[security]`. The `AutomaticLoginEnable=true` lines were left in
  `[daemon]`, and gdm kept them. The task now sets the option in the `[daemon]` section with
  `ini_file`, which replaces every copy, and runs only on a GUI host, so a host without gdm no
  longer gets the file. On Rocky 9 a file with two true lines ended with a single
  `AutomaticLoginEnable=false` under `[daemon]`, and a second run changed nothing (addresses
  ansible-lockdown/RHEL9-STIG#221; thank you @karlg100)

- **RHEL-09-171011 wrote the login banner into the wrong key, and dconf rejected it.** The task put
  the banner text in `banner-message-enable` and never wrote `banner-message-text`. Its raw line
  breaks also made `dconf update` fail ("Key file contains line ... which is not a key-value pair"),
  so the `Update_dconf` handler failed the play. The task now writes `banner-message-text` as one
  quoted value, with single line breaks and the trailing space the check text shows. On Rocky 9
  `dconf update` succeeded, `gsettings get org.gnome.login-screen banner-message-text` matched the
  XCCDF fix text exactly, and a second run changed nothing (addresses
  ansible-lockdown/RHEL9-STIG#245; thank you @karlg100)

- **RHEL-09-652060 never added the cron logging line when it was missing.** The task used `backrefs:
  true`, and with backrefs a file with no `cron.*` line is left as it is, so `insertafter` never
  ran. The task now writes the literal `cron.* /var/log/cron` line, replacing an existing `cron.*`
  selector or adding it after `# Log cron stuff`. On Rocky 9, with the cron line removed from
  `/etc/rsyslog.conf`, the line was added, `rsyslogd -N1` passed, and a second run changed nothing
  (addresses ansible-lockdown/RHEL9-STIG#222; thank you @karlg100)

- **RHEL-09-652025 left rsyslog network listeners enabled, and failed with two drop-ins.** The
  pattern for the main file was anchored at the line start, so `$ModLoad imtcp`,
  `$InputTCPServerRun`, `module(load=...)` and `input(type=...)` never matched. The drop-in task ran
  only with more than one drop-in and then stopped the play with `invalid group reference 3`. The
  task now reads `/etc/rsyslog.conf` and every file in `/etc/rsyslog.d`, including hidden ones, and
  comments out each listener line and each `module`/`input` statement, including those spread over
  several lines. Forwarders are left alone. On Rocky 9 every planted listener was commented out,
  `rsyslogd -N1` passed, and a second run changed nothing (addresses
  ansible-lockdown/RHEL9-STIG#242; thank you @karlg100)

- **Root SSH login stayed enabled from an sshd drop-in, and the play reported `ok`.** The sixteen
  tasks that comment a directive out of the other drop-ins (RHEL-09-255025 to RHEL-09-255175) passed
  the whole `find` result as the path (`item` rather than `item.path`). `replace` got a path that
  does not exist and returned rc 257, and `failed_when: rc != 257` passed only because every file
  failed. They now use `item.path` and drop the rc check, which no other task read. On Rocky 9,
  `/etc/ssh/sshd_config.d/01-permitrootlogin.conf` went from `PermitRootLogin yes` to
  `#PermitRootLogin yes`, `sshd -T` reported `permitrootlogin no`, and a second run changed nothing
  (addresses ansible-lockdown/RHEL9-STIG#241; thank you @karlg100)

- **RHEL-09-611190 never found a private key.** The task searched the literal path `/home/*/.ssh`,
  which find does not expand. Its pattern matched nothing, and the warning read `.stdout` from a
  looped result, where it is never defined. It now checks the `.ssh` directory of each interactive
  account, finds files holding a PEM or OpenSSH private key (hidden files included), and tests each
  with `ssh-keygen -y -P ''`. The warning names every key that opens without a passphrase. It also
  runs in check mode. On Rocky 9 it named an unencrypted `id_ed25519` and a hidden unencrypted RSA
  key, and it did not name a passphrase-protected key (addresses ansible-lockdown/RHEL9-STIG#226;
  thank you @karlg100)

- **Changes to chrony.conf and auditd.conf took effect only at the next restart.** RHEL-09-252020
  rewrote `/etc/chrony.conf`, and fifteen auditd controls (RHEL-09-653020 to RHEL-09-653105) edited
  `/etc/audit/auditd.conf`, but none notified a handler. chronyd and auditd kept the old settings
  until they were next restarted. The auditd.conf edits now notify `Restart_auditd`, which also
  starts auditd if it was stopped. The chrony template notifies a new `Restart_chronyd` handler,
  skipped in containers. On Rocky 9 both handlers were notified when the files changed and not on a
  second run (addresses ansible-lockdown/RHEL9-STIG#238; thank you @karlg100)

- **RHEL-09-252050 accepted extra mail relay restrictions and failed without postfix.** The check
  was a substring match, so `permit,permit_mynetworks,reject` counted as compliant. The warning
  fired only when the value was empty, postfix was never reloaded, `postconf` stopped the play when
  postfix was absent, and check mode skipped the read. The task now runs only when postfix is
  installed, reads the value with `postconf -h` (also in check mode), and compares the entries in
  order. It sets `permit_mynetworks,reject` when `rhel9stig_disruption_high` is true, and otherwise
  warns with the current value. postfix is reloaded only if it is running. On Rocky 9
  `permit,permit_mynetworks,reject` was corrected and postfix reloaded, a stopped postfix stayed
  stopped, and a second run changed nothing (addresses ansible-lockdown/RHEL9-STIG#251; thank you
  @karlg100)

- **Audit output export failed or hid missing files, and audit_only raised a false warning.** The
  `copy` method passed `flat`, which `ansible.builtin.copy` does not accept, and read the source
  from the controller, so the host failed; the `fetch` method ran with `failed_when: false` and
  `changed_when: true`, so a missing result file went unnoticed. Collection now runs in a `block`
  that copies on the managed node with `remote_src` and raises the `FETCH_AUDIT_FILES` warning from
  `rescue`, and an audit_only run collects only the pre-remediation file. On Rocky 9 both methods
  delivered the files, a missing file raised the warning, and audit_only collected its one file with
  no warning (addresses ansible-lockdown/RHEL9-STIG#231; thank you @karlg100)

- **The audit vars file broke or skipped the GUI audit tests.** The vars template was rendered
  before the Gnome and dconf discovery tasks ran. So `rhel9stig_gui` rendered false on a GNOME host
  and every RHEL-09-27xxxx test was skipped; with `rhel9stig_gui` set, `rhel9stig_dconf_db` was
  missing and the pre-remediation audit stopped with "map has no entry for key". The template also
  read the keyfile list from the wrong result and would have rendered the database name `local`
  instead of its keyfile directory `local.d`. The discovery now runs before the audit vars are
  rendered, and the template renders `local.d` and the file list from `prelim_dconf_locald_files`.
  On Rocky 9 with the GUI rules applied, RHEL-09-271025, 271065 and 271085 moved from fail to pass
  in the role's own audit (addresses ansible-lockdown/RHEL9-STIG#232; thank you @karlg100)

- **The Molecule verify step accepted executable modes for audit configuration files and SSH private
  host keys.** The RHEL-09-653110 and RHEL-09-255120 assertions used `^[0-6]00$`, which accepted
  100, 300 and 500 and rejected a mode of 0. They now use `^(0|[0246]00)$`, which accepts only 0,
  200, 400 and 600 (addresses ansible-lockdown/RHEL9-STIG#233; thank you @karlg100)

- **audit_only hardened the host when setup_audit was false.** The pre-remediation audit, the only
  path to the audit_only stop, ran only when `setup_audit` was true, so with `audit_only: true` and
  `setup_audit: false` every control ran; on Rocky 9 RHEL-09-611135 rewrote `/etc/libuser.conf`. The
  audit now runs for `run_audit` or `audit_only` whether or not `setup_audit` is set. Under
  audit_only it checks for the audit binary first and fails with a clear message when it is missing,
  and it renders the audit vars. On Rocky 9 an audit_only run without the binary failed before
  writing anything, and with the binary it audited and stopped with no control run (addresses
  ansible-lockdown/RHEL9-STIG#246; thank you @karlg100)

- **Two control task files are split so ansible-lint passes.** The fixes above took
  `tasks/Cat2/RHEL-09-232xxx.yml` to 105 tasks and `tasks/Cat2/RHEL-09-611xxx.yml` to 113, over
  ansible-lint's limit of 100 that Repo QA enforces. They are now `RHEL-09-2320xx.yml`,
  `RHEL-09-2321xx.yml` and `RHEL-09-2322xx.yml`, and `RHEL-09-6110xx.yml` and `RHEL-09-6111xx.yml`,
  imported in the same order with every task unchanged. `defaults/main/main.yml` is regenerated from
  its layout spec with a section for each new file; its only value changes are the ones above:
  `rhel9stig_aide_cron_file` is `/etc/cron.d/aide`, `rhel9stig_aide_db_file_age` is removed and
  `rhel9stig_system_uses_ipv6` is added

- **RHEL-09-611010 never set `retry` where the check text reads it.** The control set `retry=` only
  as an argument on the `pam_pwquality` lines of `system-auth` and `password-auth`, while the check
  text and fix text read `retry` from `/etc/security/pwquality.conf` or a file in
  `pwquality.conf.d`. The control now also sets `retry = 3` (`rhel9stig_pam_retry`) in
  `/etc/security/pwquality.conf`, keeping a stricter value from 1 up, and the PAM arguments stay as
  they were. On Rocky 9 a missing value became `retry = 3`, a 5 became 3, a 2 was kept, check mode
  wrote nothing and a second run changed nothing

- **RHEL-09-411015 and RHEL-09-611080 left root's password ages unset.** Both controls acted only on
  accounts with a UID from `UID_MIN` to `UID_MAX`, so root kept a maximum of 99999 days and a
  minimum of 0, and SCC failed both controls on root. Root is now included: the maximum becomes 60
  days and the minimum 1 day. The connecting user is still skipped and named in the warning. On
  Rocky 9 the new tasks set root and an interactive account to 1 and 60 days, and a second run
  changed nothing

- **RHEL-09-231095 never set `nodev` on `/boot` on a UEFI host.** The task ran only when
  `rhel9stig_legacy_boot` was true, which the role sets only on BIOS hosts, but the check text has
  no such exception, so on a UEFI host `/boot` kept no `nodev` and SCC failed the control. The task
  now runs whenever `/boot` is a separate mount, as RHEL-09-231100 already did

- **RHEL-09-672020 reinstalled `crypto-policies` on every run and could never re-apply the policy.**
  It branched on `PASS` appearing in `update-crypto-policies --check`, which prints no such word, so
  the reinstall fired on every run under `rhel9stig_disruption_high` and the `--set FIPS` branch
  never fired. Both now act only when the check reports the policy out of sync, the warning likewise
  fires only then, and the re-apply sets `combined_crypto_policy_config` rather than a literal
  `FIPS`, so a configured subpolicy is kept. On Rocky 9 with a planted back-end file the old task
  reinstalled on every run and left the check failing; the new one reinstalled and re-applied FIPS
  once, and a second run and a run on a converged host changed nothing

- **Five file mode controls added permissions instead of only removing them.** RHEL-09-232010
  (system commands), RHEL-09-232025 (`/var/log`) and RHEL-09-232035 (audit tools) set `u+x,go-w`,
  RHEL-09-232050 (interactive home directories) set `u+x,g-w,o-rwx`, and RHEL-09-412035 set
  `/etc/profile.d/tmout.sh` to `u+x,go-w,go+x`, although each check fails only on group or other
  access and `tmout.sh` is sourced, not run. They now only remove permissions: `go-w`, `g-w,o-rwx`,
  and `a-x,go-w` for an existing `tmout.sh` (a new one is created 0644). RHEL-09-232010 also lists
  files with the check text's `find` instead of parsing `ls -l`, which returned a link's target
  rather than its path. On Rocky 9 a non-executable 0666 file under `/usr/libexec` became 0644
  instead of 0744, and `tmout.sh` 0644 instead of 0755

- **RHEL-09-671020 and RHEL-09-252045 never ran.** Both were gated on a package named `ipsec`,
  but no such package exists in the Rocky 9 repositories: IPsec on RHEL 9 is the `libreswan`
  package. They now gate on `libreswan`, and RHEL-09-252045 checks the service with `systemctl
  is-active`, as the V2R10 line does. On Rocky 9 with libreswan installed and the crypto-policy
  `include` commented out of `/etc/ipsec.conf`, the old tasks were skipped and left it commented.
  The new RHEL-09-671020 restored the line, RHEL-09-252045 ran its check (no warning with ipsec
  stopped and no tunnel, a warning naming the tunnel with ipsec running and a tunnel configured),
  and a second run changed nothing

## Based on STIG V2R9 - 2026 October - Community updates

- **the molecule workflow now gates on idempotence.** It previously ran
  `create -> converge -> verify -> destroy`, deliberately skipping the idempotence step because
  converge #2 was a known non-zero-change run. That note named four causes, and all four are fixed
  in this release: the RHEL-09-411090 pam_faillock line layout, the RHEL-09-252060 package-facts
  ordering, the harness setting the root password with an unpinned salt, and the audit scan and
  fetch tasks carrying no exclusion tag. Measured from a cold `destroy` plus `converge`:
  `ok=238 changed=72 failed=0`, then idempotence `ok=209 changed=0 failed=0`. A second converge
  changing anything is now a regression rather than an expected outcome

- **the Repo QA workflow now runs on the self-hosted runner.** On `ubuntu-latest` it depended on
  GitHub-hosted runner minutes, and when those were unavailable the job was never started, so the
  static QA gate silently stopped gating. It now selects the runner's own Python 3.12 or 3.11 and
  installs the linters into a job-scoped virtualenv, as the Molecule workflow does, so nothing
  leaks into the Python the tofu pipelines share

- **the audit binary is now syver v0.13.0, replacing goss v0.5.0.** [syver](https://github.com/krameff/syver)
  is the signed continuation of the krameff goss fork and reads the same goss audit content
  unchanged. `audit_bin_url`, `audit_bin_version` and its checksums, and `audit_bin` now point at
  syver, and the download URL lowercases the architecture to match syver's asset names. Both
  checksums match the SHA-256 recorded for each binary in the release's SPDX SBOM

- **RHEL-09-252060 never applied on a first run.** It is gated on `postfix` appearing in
  `ansible_facts.packages`, but the role gathers those facts before prelim and installs postfix
  later, in RHEL-09-215101. On a freshly provisioned host the gate was false and the control
  silently skipped, applying only if the role was run a second time. Package facts are now refreshed
  immediately after the install, and only when it reports changed

- **RHEL-09-411090 and the pam_pwquality controls rewrote each other's formatting forever.** 411090
  writes the `pam_faillock.so` lines with `lineinfile`, while the RHEL-09-611xxx controls manage the
  same two files with `community.general.pamd`. The two modules agreed on the content and disagreed
  only on whitespace: pamd pads the type field to eleven characters and uses a single space before
  the module, `lineinfile` was writing wider padding. Each run, whichever went last reformatted the
  other's lines. It looked like it settled, because pamd only rewrites the file when it has a change
  of its own to make, so the conflict is invisible once everything else is stable - but a converge
  immediately after a first run always reported these six lines as changed. The `line:` values now
  use pamd's own layout, so both modules write byte-identical lines

- **RHEL-09-211020 and RHEL-09-255025 fought over the ssh banner keyword every run.** 211020 wrote
  `Banner` and 255025 wrote `banner` into the same `sshd_config`, and because both regexps are
  case-insensitive each matched the other's line and rewrote it with its own capitalization, so the
  file changed on every pass and neither control was ever idempotent
  (ansible-lockdown/RHEL9-STIG#188). 255025 now writes `Banner`, which is the capitalization the
  V2R9 fix text gives for this control. The paired audit test anchored on a lowercase `^banner` and
  is updated alongside

- **65 task names did not match the benchmark title.** The text after `PATCH |` or `AUDIT |` is what
  an operator sees in playbook output and what a reviewer matches against the STIG, and it had
  drifted across 27 controls: `FIPS 140-3 compliant` where V2R9 writes `FIPS 140-3-compliant`,
  `crypto policy` for `cryptographic policy`, `discretionary access control` missing the `(DAC)`
  the benchmark spells out, `'/etc/audit/'` carrying quote marks the benchmark does not use, and
  dropped trailing periods. Names now carry the benchmark title with its quotation marks removed,
  matching the audit content; the severity prefix, the `PATCH`/`AUDIT`/`WARN` verb and the trailing
  step qualifiers that distinguish tasks within a block are all preserved. No task logic, tag,
  condition or module argument is touched

- `collections/requirements.yml` now pins version floors instead of cloning each collection from
  git at whatever its default branch happens to be, matching the convention used across the fleet.
  `community.crypto` is dropped: the role makes no use of it, as no `community.crypto.*` module
  appears anywhere in `tasks/`, `handlers/` or `templates/`. The two that remain are used 32 and 37
  times respectively

- `.pre-commit-config.yaml`: gitleaks `v8.30.0` to `v8.30.1` and ansible-lint `v26.4.0` to
  `v26.9.0`, bringing every hook to the same revision as RHEL 10

- **two GNOME controls were applied through `gsettings` at run time.** RHEL-09-271095
  (disable-restart-buttons) and RHEL-09-271105 (Ctrl-Alt-Del, ansible-lockdown/RHEL9-STIG#190,
  Thank you @karlg100) ran `gsettings set` as a command. The
  setting did not survive a reboot, the task re-applied an already-correct value every run, and it
  fails once the key is locked. RHEL-09-271095 also carried a `loop` over the discovered dconf
  databases while its command never referenced `item`, so it ran the identical command once per
  database. Both now write into `/etc/dconf/db/<db>.d/` with `community.general.ini_file` and notify
  the existing `Update_dconf` handler, matching RHEL-09-271010 and the lock tasks beside them. The
  paired `locks/` entries that prevent a user overriding either setting were already correct and are
  untouched

- **the molecule idempotence gate could not pass** (ansible-lockdown/RHEL9-STIG#193, Thank you
  @karlg100). Running the pre- and post-remediation audits
  executes goss and the fetch step moves the resulting files, so they report changed on every pass,
  and the benchmark facts template recomputes a timestamp each run. The exclusion tag is applied
  where the audit stage is imported rather than on the individual commands: tagging only the
  commands would skip the audit run while leaving its capture task to read an output file that was
  never produced. `Show Audit Summary` is included because the `audit_results` default interpolates
  `pre_audit_results`, which only the audit stage sets

- **`rhel9stig_sssd` was referenced but never defined.** `rhel9stig_sssd_config_certmap` builds the
  certmap stanza from `rhel9stig_sssd.domain` and `rhel9stig_sssd.rulename`, neither of which
  existed anywhere in the role, so enabling `rhel9stig_sssd_configure` failed RHEL-09-631015 with an
  undefined variable. The defect was invisible because the toggle defaults to false. The variable is
  now defined with the benchmark's own example values, `domains` derives from it rather than being
  hardcoded to a different domain, and a stray double quote that would have been written into
  `/etc/sssd/sssd.conf` after the rule name is removed along with the quotes around `matchrule`,
  which the benchmark does not use

- **RHEL-09-231110, RHEL-09-231115 and RHEL-09-231120 were one task that discarded existing mount
  options.** The three were folded into a single `ansible.posix.mount` whose `opts` were built as
  `defaults` plus a ternary per control, which replaces the mount's current options rather than
  adding to them, so anything already set on `/dev/shm` was silently dropped. Being one task also
  meant disabling any one toggle still re-applied the other two and the task remounted on every run.
  They are now three tasks, each gated on its own toggle and on the option not already being
  present, each preserving `item.options` from `ansible_facts['mounts']`. The no-mount case keeps
  its warning and warning count

- **two display-only debug tasks reported changed on every run.** The reboot-skipped warning in
  `tasks/main.yml` and the firewalld findings message in RHEL-09-251035
  (ansible-lockdown/RHEL9-STIG#191, Thank you @karlg100) print configuration and
  change nothing, so both are now `changed_when: false`. RHEL-09-433016 deliberately keeps
  `changed_when: true`: it carries `notify: Restart fapolicyd`, and a debug task reports ok, so
  without it the handler would never fire. A comment records that, since it is the obvious candidate
  for a future sweep

- **the benchmark version string moves from `v2r9` to `v2.9.0`.** `benchmark_version` in
  `defaults/main/main.yml` is the single source: `audit_git_version` derives the audit branch from
  it as `benchmark_{{ benchmark_version }}`, the goss bridge stamps it into every scan report, and
  the pre- and post-scan filenames embed it. The paired audit content is published on a new
  `benchmark_v2.9.0` branch; `benchmark_v2r9` is left in place, so a role still on the old string
  keeps resolving. The benchmark revision is unchanged - this is a version string format change,
  not a release upgrade
- **RHEL-09-611050 and RHEL-09-611055 shipped the wrong hashing cost.** `rhel9stig_pam_rounds`
  defaulted to `5000` where both fixtexts require `rounds=100000`. A site accepting the default got
  a weaker password hash than the benchmark mandates
- **PAM settings did not survive authselect** (ansible-lockdown/RHEL9-STIG#184). The pam_unix,
  pam_pwquality and pam_faillock controls edited `/etc/pam.d` directly, which authselect generates,
  so the next `authselect select` put back the stock lines. A new `rhel9stig_uses_authselect`
  (default `false`) makes them write to `/etc/authselect/custom/<rhel9stig_authselect_custom_profile>`
  and run `authselect apply-changes` instead, with nullok and faillock handled as authselect features.
  A host on any other profile is copied onto the custom profile, keeping its features, only with
  `rhel9stig_disruption_high` and outside check mode. authselect refuses that switch on a host whose
  `/etc/pam.d` was edited directly, such as by an earlier run of this role, unless
  `rhel9stig_authselect_force_select` is set. `rhel9stig_add_faillock_without_authselect: false` still
  selects the authselect path. The old prelim also selected a custom profile it never created, and
  re-selected it on every run
- **RHEL-09-255045 could not correct an existing `prohibit-password`.** The lineinfile regexp
  enumerated `(yes|no|true|false)`, so against a host already set to `prohibit-password` nothing
  matched and the directive was appended rather than replaced, leaving two conflicting entries. The
  regexp now matches the key and any value, and `\b` keeps it from matching longer key names
- **the reboot block ran whenever handlers had flushed** (ansible-lockdown/RHEL9-STIG#192, Thank
  you @karlg100). It carried no block-level condition, only
  per-task `skip_reboot` guards, so with `skip_reboot: false` the role rebooted on every run whether
  or not anything required it. It is now gated on `change_requires_reboot`
- **the auditd reboot signal never fired** (ansible-lockdown/RHEL9-STIG#198, Thank you
  @karlg100). `Schedule auditd reboot` is a debug handler notifying
  `Restart_auditd` and `Change_requires_reboot`, and a debug task reports ok rather than changed, so
  neither notify ran. No other member of the `auditd_checks` group sets `change_requires_reboot`, so
  nothing else covered it. `changed_when: true` added
- **the benchmark facts block guarded on a variable that is never set.** `tasks/main.yml` tested
  `post_audit_summary`, which nothing in the role assigns; the template it renders consumes
  `post_audit_results`. Both guard clauses collapsed to "run whenever the local audit fact is
  absent", and the template then failed with `post_audit_results is undefined` on any host where the
  post-remediation audit had not run. The guard now tests `post_audit_results`, and the template
  omits the `audit_summary` line rather than failing when it is undefined

- **audit configuration could not be overridden from inventory.** `vars/audit.yml` was loaded with
  `include_vars`, which sits at precedence 18 and outranks inventory group vars, play vars and host
  vars, so any value a user set for `audit_git_version` or the other audit settings was silently
  discarded. `defaults/main.yml` is now the directory `defaults/main/`, the audit settings move to
  `defaults/main/audit.yml` at defaults precedence, and the `include_vars` task is removed. Settings
  are now overridable the way the documentation has always implied
- the Repo QA workflow pin moves from checker release 2.8.1 to 2.8.4. 2.8.1 resolves the role's
  defaults as the single path `defaults/main.yml` and exits 1 when that file is absent, so the
  directory split above would fail the workflow before any check ran. 2.8.4 resolves either a
  `main.yml` file or a `main/` directory
- the parent company name is Quantum Sky, not Tyto Athene. Renamed in `LICENSE`, `meta/main.yml`
  and the `company_title` in `vars/main.yml`. Checker release 2.8.4 flags the first two; the third
  it does not check, and was found by scanning the rest of the repository for the same string.
  Deliberately not renamed: existing entries in this file, which record what was true when written
- `molecule/ubi/prepare.yml` used `ignore_errors: true` on the supporting-package install. A partial
  install is the expected outcome on UBI, which does not carry every package in the list, so the
  task now uses `failed_when: false`. `ignore_errors` marks the task failed and continues, which is
  what ansible-lint's `ignore-errors` rule flags; this was the role's only lint finding

- **molecule now runs on the self-hosted runner**, the same one the pipeline workflows already use,
  rather than a GitHub-hosted one. Those pipelines are AWS and tofu runs that need no container
  runtime, so the workflow probes for a usable Docker daemon with `docker info` and installs one
  from the distribution's repositories only when that probe fails. A provisioned runner pays a
  single extra command. The runner must still permit privileged containers with `cgroupns: host`
  and a `/sys/fs/cgroup` bind mount, which no workflow step can grant
- **`actions/setup-python` cannot resolve an interpreter on that runner.** It reads a tool cache or
  `actions/python-versions`, and a self-hosted Rocky host has neither, so it fails with
  `The version '3.12' with architecture 'x64' was not found for rocky 10.2` and the suite never
  reaches molecule. The workflow now selects the interpreter the runner already ships and installs
  into a job-scoped virtualenv, leaving the shared runner's system Python alone. The destroy step
  is guarded on molecule being present, so a failure before the virtualenv exists no longer
  surfaces as a misleading `command not found`
- **the molecule prepare bootstrap was not idempotent, despite saying it was.** Both scenarios ran
  `dnf install -y python3 sudo iproute openssh-server openssh-clients` through `raw` on every
  create. On dnf5 that is not a no-op for an already installed package: when the repositories
  carry a newer build than the image ships, it tries to resolve an upgrade, reports that it cannot
  install the best candidate, and exits non-zero, which fails the whole create. The test images
  track moving tags while repository metadata moves independently, so this surfaces on its own
  schedule rather than in response to any change here. The bootstrap now asks dnf only for
  packages `rpm -q` reports absent

- **the pre-remediation audit checks named goss where the role means any audit binary.** The task
  tests `audit_bin`, which is configurable, but the register, the assert message and two task names
  all said "goss". `prelim_goss_available` is now `prelim_audit_bin_available` and the wording
  refers to the audit binary. Deliberately unchanged: the `goss_template` tag, which is published
  and would break `--tags goss_template` for anyone using it, and `goss.yml`, which is a real
  filename

- **Check mode failed, and RHEL-09-411015 could fail or silently do nothing.** The
  `Restart_sssd` handler had no package guard, so a `--check` preview on a host without sssd failed
  once the faillock tasks notified it; it now runs only when `sssd` is in `ansible_facts.packages`.
  RHEL-09-411015 tested `ansible_user not in item`, which errors when the inventory does not set
  `ansible_user` and, being a substring test, also skipped any account whose name contains it. It
  now compares each account to `rhel9stig_playbook_user` exactly, and its AUDIT read carries
  `check_mode: false` so a preview reaches the PATCH. Its `passwd -x` call took `failed_when` from
  the AUDIT register rather than its own result, so a failed `passwd` reported changed and left the
  account untouched; it now fails on its own exit code. RHEL-09-212010 sets `diff: false`, as
  `--diff` would print the GRUB2 password hash. The audit is skipped with a warning under
  `--check`, since the binary and content are only downloaded in a real run and the pre-audit
  assert failed before any remediation
- **RHEL-09-231010, RHEL-09-231015 and RHEL-09-231035 warned when the file system was separate,
  not when it was missing (ansible-lockdown/RHEL9-STIG#205).** Each warning ran only when `/home` (or
  `rhel9stig_home_filesystem`), `/tmp` or `/var/tmp` was in the mount list, so a compliant host got
  the warning and a host without the mount did not. The condition is now `not in`, checked against the mount
  points in `/proc/mounts`. The Ansible mount facts leave out tmpfs, so a `/tmp` on tmpfs would
  otherwise still warn; `mount_names`, which nothing read, now holds that list. With `/home` on a
  volume, `/tmp` on tmpfs and `/var/tmp` not mounted, the warnings went from 231010 (wrong) to
  231035 only. Thank you @mbc3
- **RHEL-09-631015 broke sssd when `rhel9stig_sssd_configure` was true (ansible-lockdown/RHEL9-STIG#206).** The
  certificate mapping block was written with `<!-- BEGIN ... -->` markers, which sssd.conf does not
  accept as comments, so sssd failed to start ("Equal sign is missing"). The markers are now
  `# BEGIN` and `# END`, and the task first removes a block written with the old markers, so a host
  that already has one is repaired rather than given a second block. On such a host sssd started
  again and `sssctl config-check` reported no issues; a second run changed nothing. Thank you @mbc3
- **The audit binary is now syver v0.16.0 instead of v0.13.0.** `audit_bin_version` pins the
  v0.16.0 release and its published checksums. `audit_bin_verify_signature` (default false)
  verifies the release `SHA256SUMS` signature with gpg from the base OS against
  `audit_bin_signing_key_fingerprint`, and checks that the signed file lists the pinned checksum
  before the download. `audit_bin_url` is now built from the new `audit_bin_release_url`, which
  the signature check also reads
- **Check mode reported changes for RHEL-09-411070 and RHEL-09-611010 that a real run would not
  make.** Read-only lookups that check mode skipped left their results empty. With `UID_MIN` and
  `UID_MAX` unread, 411070 looped over system accounts such as `sync`, `shutdown` and `halt` and
  reported it would change their home directory, `/sbin`. 611010's
  greps for `pam_pwquality.so` returned nothing, so it took the path for a file with no
  `pam_pwquality` line. The `UID_MIN`/`UID_MAX` reads, the interactive user and home lookups, the
  empty-password lookup and the two 611010 greps now run in check mode too. Real runs are
  unchanged
- **RHEL-09-232260 failed on any host with an unlabeled device file.** The scan printed each match
  with `-printf "%p %Z"`, which has no newline, so every match and its SELinux context ran together
  as one loop item and `restorecon` was handed the context as a path. It now prints one path per
  line
- **RHEL-09-671015 never found an account to lock.** Its scan was `grep -v ":$6$"` in double quotes,
  so the shell expanded `$6` and the pattern removed every line; with `rhel9stig_disruption_high`
  on, no account was locked and the play reported `ok`. It now uses `grep -vF ':$6$'`, which keeps
  only accounts whose hash is not SHA-512, and the lock skips `root` and
  `rhel9stig_playbook_user`, as RHEL-09-411015 already does. The warning names RHEL-09-671015
  instead of control 010120
- **RHEL-09-251020 stopped the play on a host with no default IPv4 route, and RHEL-09-215105 warned
  on every host in check mode.** The default for `rhel9stig_custom_firewall.interface`
  read the interface of the default route, which such a host does not have. It is now empty there, no
  interface is moved into the zone, and the role warns and counts it. The interface can now also be a
  list; a list was previously passed to `firewalld` as a single item. RHEL-09-215105 read the current
  policy with `command`, which check mode skips, so with `rhel9stig_disruption_high` false a `--check`
  run warned that the policy was not FIPS on every host, including one already set to FIPS, and named
  no current policy. The read now runs in check mode too

## Based on STIG V2R9 - 2026 August - Contributing guide and README refresh

- replaced `CONTRIBUTING.rst` with `CONTRIBUTING.md`, carrying the current Ansible-Lockdown
  contributing guide. It adds the approved-contributor model for pull requests, keeps issues open to
  everyone, and retains the DCO 1.1 text and the GPG plus Signed-off-by requirements
- `README.md`: added a Contributing section pointing at `CONTRIBUTING.md`, and refreshed the
  Community Contribution section, which still described the previous open pull request workflow and
  so contradicted the new guide
- `README.md`: removed the decorative emoji from headings, and switched the social badge from
  `twitter.com` to `x.com`

## Based on STIG V2R9 July 2026 - Fact Access Via ansible_facts

- `tasks/main.yml` read one fact through the injected top-level name, `ansible_local`, in the `when:` of the task that writes the benchmark facts file. `INJECT_FACTS_AS_VARS` defaulting to `true` is deprecated and the behaviour is removed in ansible-core 2.24, at which point that name becomes undefined. It now reads `ansible_facts['local'][...]`, matching the eleven `ansible_facts[...]` references already in the same file
- this was the only injected fact left in the role. The other `ansible_*` names here are deliberately untouched because they are not facts and have no `ansible_facts` equivalent: `ansible_version` and `ansible_run_tags` are magic variables, `ansible_connection` and `ansible_user` are connection variables, and `ansible_facts_path` is this role's own default variable despite the name. Converting `ansible_connection` in particular would disable container detection
- the deprecation warning never appeared in CI for this line, and will not disappear now, because Jinja's `or` short-circuits: molecule runs with `run_audit: true`, so `post_audit_summary` is defined, the left operand is true and the operand holding `ansible_local` is never evaluated. The path that does evaluate it is the default one, since `run_audit` defaults to `false`, so this was only ever going to surface on ordinary consumer runs rather than in the pipeline
- the failure mode at 2.24 would have been silent rather than loud. With a chainable undefined, which modern ansible-core uses, the nested subscript yields undefined, `is undefined` becomes true and the task starts running on every pass regardless of whether audit details already exist; with a strict undefined it raises instead. Verified both outcomes against Jinja directly
- behaviour is unchanged today: rendered both the old and new expressions with local facts present and absent, and they agree in both cases

## Based on STIG V2R9 July 2026 - Lint Suppression Cleanup

- removed six dead `# noqa` directives that suppressed nothing. Five named `command-instead-of-module` (RHEL-09-214010 x2, RHEL-09-214030, RHEL-09-231110/231115/231120, RHEL-09-231200) and one named `shell-instead-of-command` (RHEL-09-411025). ansible-lint keys `command-instead-of-module` on the first word of the command, and the earlier shell/command pass prepended `set -o pipefail` to every shell task - so the first word became `set` rather than `mount` or `rpm`, the rule stopped matching, and the suppressions went silently dead. Verified by running ansible-lint with all six removed: still clean, zero `command-instead-of` findings
- the RHEL-09-411025 directive was never valid: `shell-instead-of-command` is not an ansible-lint rule (the real id is `command-instead-of-shell`), so it suppressed nothing from the day it was added. Even the correctly spelled rule would not fire there, because it exempts tasks that set `executable` and the command contains shell metacharacters
- three of the six sat inside the block scalar on the `rpm ...` line rather than on the module line, so they were part of the command string handed to the shell and ran as shell comments rather than as lint metadata
- the `command-instead-of-module` directive on the `Restart_auditd` handler is retained: its command begins with `service`, which is in the rule's module map, so that one genuinely suppresses a finding
- audited the role's remaining `# noqa` directives the same way, by stripping all of them and recording which rules then fired. Seven more were dead and are removed: two `name[template]` in tasks/pre_remediation_audit.yml, two `yaml[line-length]` on the pre/post remediation run_audit.sh invocations, two `no-changed-when` on the AIDE handler conditions, and one `template-instead-of-copy` on RHEL-09-211045
- the `name[template]` result splits on where the Jinja expression sits, since the rule is "Jinja templates should only be at the end of 'name'": the two removed names end with `{{ audit_conf_dir }}` and `{{ benchmark }}` so the rule never fired, while the three retained ones place the template mid-string or leading and genuinely need the suppression
- the two `yaml[line-length]` directives were inert because .yamllint disables the line-length rule outright, so there was nothing to suppress
- nine directives are retained and verified load-bearing: three `name[template]`, five `no-handler`, and the `command-instead-of-module` on `Restart_auditd`. Removing all sixteen produced exactly nine findings; removing only the seven dead ones leaves ansible-lint clean

## Based on STIG V2R9 July 2026 - August Public Issue Fixes

- templates/etc/aide.conf.j2: corrected the AIDE 0.18 version boundary. The input-database and verbosity gates tested `version_compare('0.18', '<=')` while the newer rule-syntax gates use `>=`, so at exactly AIDE 0.18.x the template rendered the legacy `database=` directive and `verbose=5` - both of which 0.18 removed - and `aide --init` failed. Both gates now use `<`, matching the comments already in the file and the `>=` gates further down. This is on the default path: `vars/main.yml` sets `aide_version_prechanges: '0.18'` as the fallback for `discovered_aide_version`, so any host where the aide package fact is unavailable rendered the broken config (addresses ansible-lockdown/RHEL9-STIG#182; thank you @pdlewisiw)
- tasks/prelim.yml: `PRELIM | Discover auditd rules files` searched the relative path `etc/audit/rules.d` instead of `/etc/audit/rules.d`. `ansible.builtin.find` does not fail on a missing path - it warns and returns an empty list - so RHEL-09-653110's file-mode sub-task looped zero times and the audit config modes were silently never applied (addresses ansible-lockdown/RHEL9-STIG#177; thank you @mbc3)
- handlers/main.yml: the `Rebuild_grub` handler now appends `--update-bls-cmdline` on RHEL 9.3 and later, matching DISA's own fixtext, which splits the rebuild command on that version boundary. Without the flag a bare `grub2-mkconfig` does not rewrite the BLS entries' `options=` lines, so the five controls that edit `GRUB_CMDLINE_LINUX` (RHEL-09-212035, 212040, 212050, 212055, 653120) never reached the running kernel cmdline on 9.3+. The flag is version-gated because it does not exist on 9.0-9.2 (addresses ansible-lockdown/RHEL9-STIG#176; thank you @mbc3)
- handlers/main.yml: the `Reload auditd rules` and `Schedule auditd reboot` handlers compared the registered result object `discovered_auditd_uid_immutable_check` against the strings `'0'` / `'1'` instead of its `.stdout`. A registered dict never equals a string, so that condition was always false and `augenrules --load` never ran after an audit rule change. The sibling condition on `discovered_auditd_unauth_immutable_check.stdout` was already correct
- handlers/main.yml: the auditd check, reload, reboot-schedule and restart handlers are now gated on `not system_is_container`. They previously ran in containers - reading `/etc/audit/audit.rules` and invoking `service auditd restart` - even though the auditd rules themselves are disabled there via vars/is_container.yml
- RHEL-09-215060: the TFTP secure-mode setting is now written as a systemd drop-in at `/etc/systemd/system/tftp.service.d/tftp.service.conf` (new template) instead of a `lineinfile` edit to the RPM-owned `/usr/lib/systemd/system/tftp.service`. Modifying the vendor unit changes its hash and makes RHEL-09-214030's `rpm -Va` integrity check report a finding - the same conflict RHEL-09-611195/611200 were changed to avoid. Only applies when `rhel9stig_is_tftp_server` is true

## Based on STIG V2R9 July 2026 - Repo QA CI

- added .github/workflows/repo_qa.yml: runs the Ansible-Lockdown QA checker as a pass/fail gate on pull requests to `latest` and `benchmark*`, pushes to `latest`, a weekly schedule and on demand. Roughly 90 seconds end to end, no secrets. Complements the Molecule workflow (which gates runtime behaviour) and runs in front of the tofu/EC2 pipelines rather than replacing them
- the checker is **checked out at pinned tag 2.8.1**, not pip-installed: several checks load helpers from the tool's scripts/ directory at runtime via importlib and that directory is not packaged (no `__init__.py`, and its pyproject declares no packages/py-modules), so a module-only install would silently degrade the audit_vars, shell_pipefail and rule_coverage checks. Pinning also means a checker release cannot change this repo's CI result on its own
- the workflow installs `yamllint==1.38.0` and `ansible-lint==26.4.0`, matching the versions pinned in .pre-commit-config.yaml so CI and the local hook agree. Both are optional dependencies of the checker guarded by `shutil.which`, so omitting them would leave those two checks reporting SKIP and quietly remove 2 of the checks capable of emitting FAIL
- the run uses `--no-report` (nothing is written into the repo; results go to the build log via `--console`) and `--skip spelling,grammar` (the two prose checks are excluded from the gate)
- the run uses `--strict`, which is load-bearing rather than cosmetic: most findings in this role are WARN severity, and a verified regression test showed an unquoted file mode exits 0 without `--strict` and 1 with it. Without the flag the gate would pass silently on that class of defect
- **no .qa_baseline.json on this branch, and that is the single intended difference from the V2R8 copy of this workflow.** V2R8 needs a baseline to absorb 8 pre-existing `Audit Variable Placement` findings; this branch already carries the audit-variable alignment that resolves them, so it runs clean with nothing suppressed (13 PASS, 2 SKIP, 0 WARN). An empty baseline file was deliberately not committed - it would suppress nothing while inviting "just regenerate the baseline" as a way to silence real findings. If this branch ever accrues debt worth deferring, add the `--baseline` flag and a freshly generated file together; never copy the V2R8 baseline, which records findings that do not exist here

## Based on STIG V2R9 July 2026 - Molecule CI

- added .github/workflows/molecule.yml: runs the `default` and `ubi` molecule scenarios on GitHub-hosted `ubuntu-latest` runners in a `fail-fast: false` matrix, on pull requests to `latest` and `benchmark*`, pushes to `latest`, a weekly schedule and on demand. A fast, secret-free gate in front of the existing tofu/EC2 pipelines, not a replacement for them
- the workflow runs `create` -> `converge` -> `verify` -> `destroy` rather than `molecule test`, deliberately omitting the `idempotence` step: converge #2 for this role is a known non-zero-change run (the `rhel9stig_disruption_high`-gated RHEL-09-411090 pam_faillock/authselect settle, RHEL-09-252060 /etc/aliases, and the harness tasks that always report changed), so gating on it would fail for reasons that are not regressions. The goss audit JSONs upload as a `molecule-audit-<scenario>` artifact for inspection but do not gate the build, since post-scan failures are expected in a container. The gate is converge finishing `failed=0` across all 445 rules, read alongside the goss deltas; verify.yml is a narrow regression check on top, and in a container all but one of its assertions skip by design (documented in molecule/README_Molecule_QuickStart.md)
- the container platform in molecule/default/molecule.yml and molecule/ubi/molecule.yml now reads from `${MOLECULE_DOCKER_PLATFORM:-linux/arm64}` instead of a hardcoded `linux/arm64`. Unset it resolves to the previous value, so local Apple Silicon runs are unchanged; CI exports `linux/amd64` for the amd64 runners. Both images are multi-arch. Note that `pre_build_image: true` means a cached image of the wrong architecture fails container creation rather than re-pulling, so forcing a non-native arch locally needs a `docker rmi` first
- the workflow installs `community.docker` and `ansible.posix` explicitly: the molecule docker driver requires both, `ansible-core` bundles no collections, and collections/requirements.yml does not carry `community.docker`. Python is pinned to 3.12 because the converge plays call `password_hash('sha512')`, which falls back to the stdlib `crypt` module removed in 3.13, and `passlib` is installed as it is declared nowhere in this repo
- added molecule/ubi/verify.yml, which imports molecule/default/verify.yml so the assertions have a single source of truth. Without it `molecule verify -s ubi` was a silent no-op - the ansible verifier logged `Executed: Missing playbook` and exited 0, so the scenario reported green having asserted nothing
- molecule/default/verify.yml now tolerates an absent /etc/audit/rules.d/audit.rules: it stats the file before slurping and defaults the content to an empty string, so the marker-gated audit assertions skip cleanly on UBI (where the `audit` and `aide` packages are subscription-gated and the file is never created) instead of the ungated slurp failing the play outright on that target. Note that RHEL-09-211045's positive check and RHEL-09-255120 also skip in any container - the drop-in and the SSH host keys do not exist there - so exactly one assertion fires under molecule; see molecule/README_Molecule_QuickStart.md
- molecule/README_Molecule_QuickStart.md documents the architecture override, the CI sequence and why idempotence is not gated, and corrects the gotcha table entry that described an empty `verify` step as expected - it is a missing-playbook defect, not a pass

## Based on STIG V2R9 July 2026 - Benchmark V2R9 Upgrade

- V2R9 benchmark bump (446 -> 445 rules; 1 rule removed, 0 added, 21 content changes, 5 metadata-only revision bumps), derived by diffing the V2R8 vs V2R9 XCCDF and cross-checked against the DISA V2R9 revision history
- RHEL-09-252035 (V-257948): added systemd-resolved support (addresses ansible-lockdown/RHEL9-STIG-Audit#31). When `rhel9stig_dns_processing_mode` is `systemd-resolved` the role now writes the configured nameservers to the `DNS=` key of `/etc/systemd/resolved.conf` (`[Resolve]` section, via ini_file) and notifies a new `Restart_systemd-resolved` handler - under systemd-resolved `/etc/resolv.conf` holds only the 127.0.0.53 stub, so the servers must be set in resolved.conf. Also exposed `rhel9stig_dns_processing_mode` through the goss bridge template (templates/lockdown_audit.yml.j2) so the paired audit selects the correct file to check
- benchmark_version bumped v2r8 -> v2r9 in defaults/main.yml
- README banner updated V2R8 -> V2R9 with the new DISA download URL (01 July 2026)
- RHEL-09-255130 (V-258002, SSH daemon compression) removed per V2R9 - dropped the task in tasks/Cat2/RHEL-09-255xxx.yml, the rhel_09_255130 toggle and the orphan rhel9stig_sshd_config_compress var in defaults/main.yml, and both entries in templates/ansible_vars_goss.yml.j2 (the shared Restart_sshd handler is retained for the surviving SSH controls)
- RHEL-09-653110 (V-258171): audit config file mode tightened 0640 -> 0600 (symbolic `u-x,g-wx,o-rwx` -> `u-x,g-rwx,o-rwx`) on /etc/audit/audit.rules, /etc/audit/auditd.conf and the discovered rules files
- RHEL-09-211045 (V-257784): the Ctrl-Alt-Del burst drop-in must now end in `.conf` - renamed templates/etc/systemd/system.conf.d/55-CtrlAltDel-BurstAction.j2 to `...BurstAction.conf.j2` and updated the template dest and lineinfile path to `/etc/systemd/system.conf.d/55-CtrlAltDel-BurstAction.conf`
- Audit rule syntax modernized in templates/etc/audit/rules.d/audit.rules.j2 per V2R9 (watch -> syscall form): RHEL-09-654215/654220/654225/654230/654235/654240/654245 (identity) and RHEL-09-654250/654255 (logins) now emit b32+b64 `-a always,exit -F path=<path> -F perm=wa ... -k <key>` pairs; 654250/654255 also carry `-F auid>=1000 -F auid!=unset`; RHEL-09-654097 (V-279936) replaced its two cron watches with the four crond_t `execve` syscall rules. The opasswd rule keeps `/etc/security/opasswd` - the V2R9 fixtext path `/etc/opasswd` is a DISA typo and the V2R9 check-content agrees with `/etc/security/opasswd`
- RHEL-09-255120 (V-258000) title corrected to "mode 0600 or less permissive" (the task already applied 0600; V2R9 reworded the title from 0640)
- RHEL-09-611180 (V-258125) title updated "pcscd service" -> "pcscd socket" to match the V2R9 title change (the task already enables pcscd.socket)
- Title reconciliation to V2R9 XCCDF: RHEL-09-214020 corrected from a copy of the 214025 title to "must check the GPG signature of locally installed software packages before installation" (the task configures localpkg_gpgcheck); RHEL-09-255065 "SSH client connections" -> "SSH server connections"; RHEL-09-255075 dropped "DOD-approved" and "client" -> "server" connections; RHEL-09-671020 "FIPS 140-2/140-3" -> "FIPS 140-3"; RHEL-09-653040 restored the dropped word "reaches"
- 25 SV-* rule-revision tags updated to their V2R9 revisions (RHEL-09-211045, 213010/213015/213025/213070/213075/213080, 215015, 232040, 255120, 411070, 611010, 611180, 653110, 654097, 654215-654255, 671015)
- restored the dropped RHEL-09-231110 identifiers `SV-257863r1155633_rule` + `V-257863` on the consolidated /dev/shm nodev/nosuid/noexec task (tasks/Cat2/RHEL-09-231xxx.yml); the block had duplicated 231120's `SV-257865`/`V-257865` and dropped 231110's own pair
- fixed 3 pre-existing task-tag trifecta typos where the SV- number and V-number disagreed within one control (SV was correct, V was off by one), corrected against the V2R9 XCCDF: RHEL-09-271090 `V-258029` -> `V-258028`, RHEL-09-433015 `V-258089` -> `V-258090`, RHEL-09-232104 `V-270175` -> `V-270176`
- zero-padded 34 malformed short CCI tags to their canonical six-digit form across tasks/Cat1/RHEL-09-4xxxxx.yml, tasks/Cat1/RHEL-09-6xxxxx.yml, tasks/Cat2/RHEL-09-271xxx.yml and tasks/Cat2/RHEL-09-433xxx.yml (e.g. `CCI-00366` -> `CCI-000366`); every padded value was verified present in the owning rule's V2R9 CCI set
- added molecule/default/verify.yml (the ansible verifier was previously a no-op): container-aware assertions that check the V2R9 syscall audit rules and the 0600 audit-config modes on a managed host, verify the 211045 drop-in uses the `.conf` suffix (and the old suffixless path is gone), and confirm SSH private host keys are 0600 or less permissive; audit-rule assertions skip cleanly where auditd is unmanaged (containers) instead of false-failing
- removed the hardcoded `audit_git_version` from both molecule scenarios (default, and the ubi scenario that had drifted to the stale benchmark_v2r7) in each scenario's molecule.yml host_vars and converge.yml. The value was inert there anyway: `vars/audit.yml` loads it via `include_vars` (precedence 18, which outranks molecule play/host vars) and already derives it as `benchmark_{{ benchmark_version }}`. Molecule now tracks the audit branch from the single `benchmark_version` source in defaults/main.yml with no drift; pin a QA branch at run time with `--extra-vars 'audit_git_version=<branch>'`. Verified: a converge with no pin resolves to and clones benchmark_v2r9
- removed 6 phantom container-skip entries from vars/is_container.yml (rhel_09_232265, 251025, 652035, 654260, 672035, 672040) that map to no rule in the role or in any RHEL 9 STIG XCCDF (V2R7/V2R8/V2R9); they were inert (no matching toggle to override) and pre-dated this cycle
- aligned the audit-variable layout to the RHEL10-STIG convention: moved 7 role-internal audit constants (audit_max_concurrent, get_audit_binary_method, audit_bin_copy_location, audit_content, audit_conf_source, audit_conf_dest, audit_log_dir) from defaults/main.yml to vars/audit.yml (they are not intended as user overrides); added audit_bin_validate_certs (default true) to vars/audit.yml and wired it into the audit-binary get_url task; renamed the goss bridge template templates/ansible_vars_goss.yml.j2 to templates/lockdown_audit.yml.j2 and updated its src reference. The user-facing audit toggles (run_audit, audit_only, audit_run_heavy_tests, fetch_audit_output, audit_output_collection_method, audit_output_destination) remain in defaults/main.yml

## Based on STIG V2R8 April 2026 - Benchmark V2R8 Upgrade

- V2R8 benchmark bump (446 -> 446 rules; updates-only, no add/remove)
- 8 rules severity-bumped medium -> high: RHEL-09-215100, 215105, 255064, 255065, 255070, 255075, 671020, 672050 (moved Cat2 -> Cat1 across grouped task files; tags updated to CAT1)
- 27 SV-* tag revisions updated to V2R8 IDs (context-aware replacement anchored on RHEL-09-NNNNNN)
- 17 PRE-EXISTING SV-ID drifts in tasks fixed to V2R8 XCCDF values (V2R7 cycle missed these); 3 had wrong base SV numbers - V-* tags corrected for RHEL-09-231120 (V-257863 -> V-257865), RHEL-09-253025 (V-257959 -> V-257960), RHEL-09-411065 (V-258051 -> V-258052)
- benchmark_version bumped v2r7 -> v2r8 in defaults/main.yml
- README banner updated V2R7 -> V2R8 with new DISA download URL
- tasks/Cat2/RHEL-09-672xxx.yml removed (only rule 672050 lived there; emptied by sev-bump move) and corresponding import removed from tasks/Cat2/main.yml
- molecule audit_git_version pinned to benchmark_v2r8 in default scenario
- fixed templates/ansible_vars_goss.yml.j2 duplicate top-level rhel9stig_dns_servers key: IPv4 and IPv6 blocks merged into a single emit (dual-stack render previously produced invalid YAML)
- removed orphan `listen: Restart_sysctl` alias on Reload_sysctl handler (dead code - all 17 notify refs target the handler name directly)
- RHEL-09-611180: enable `pcscd.socket` instead of the `pcscd` service, per the V2R8 XCCDF fixtext (`systemctl enable --now pcscd.socket`); added the missing CCI-004046 tag. Aligns with the RHEL9-STIG-Audit socket check. Task title left as the DISA-verbatim "pcscd service".
- RHEL-09-431015: corrected the task title to the DISA-verbatim "RHEL 9 must enable the SELinux targeted policy" (was a stale faillock-context description; logic and IDs were already correct)
- RHEL-09-212055: corrected the four sub-task titles that were copy-pasted from 212050 ("mitigations against processor-based vulnerabilities") to "enable auditing of processes that start prior to the audit daemon" (logic already correct)
- trimmed trailing blank line at end of tasks/Cat2/RHEL-09-215xxx.yml (yamllint empty-lines error)
- molecule default scenario aligned with RHEL8-STIG sibling: enabled rhel9stig_disruption_high (exercises full code path in throwaway container), fetch_audit_output (auto-copies audit summary out of container), audit_output_destination pinned to <working_dir>/_temp_fetched_audits/; prepare.yml adds openssl-pkcs11 + opensc for PAM smartcard coverage
- added `rhel9stig_shell_executable` (default `/bin/bash`) in vars/main.yml and applied `args: executable` to the `ansible.builtin.shell` tasks that require a shell (pipe, glob, `&&`, or a shell builtin) so the interpreter is explicit and overridable to a POSIX shell such as dash or ash for container runs
- converted single-command shell tasks that need no shell to `ansible.builtin.command` (RHEL-09-212010 grub-password check, RHEL-09-232190/232195/232205/232215, RHEL-09-611010 system-auth/password-auth checks, and the prelim sudoers-file find)
- converted `ansible.builtin.command` tasks that actually use shell features to `ansible.builtin.shell` so they work as intended (the command module was passing `|`/`>`/`&&`/globs as literal arguments): RHEL-09-215035, RHEL-09-232260, RHEL-09-411045, RHEL-09-652040, RHEL-09-652045
- standardized every remaining `ansible.builtin.shell` task on the multi-line block-scalar (`|`) form with `set -o pipefail` as the first line, so the convention is uniform across the role; non-piped shell tasks (glob, `&&`, redirect) now carry `set -o pipefail` too, where it is a harmless no-op
- RHEL-09-652050: rewrote the grep alternation `'a|b'` as `grep -e 'a' -e 'b'` (identical match) so the `|` is unmistakably part of the regex, not a shell pipe
- added molecule/README_Molecule_QuickStart.md - quick-start guide for the default scenario covering venv (no 2.16 pinning needed on RHEL 9), host_vars, expected results, and gating-run command sequence
- fixed RHEL-09-252050 PATCH when-clause: removed literal-string quoting around the `or rhel9stig_postfix_client_conf not in discovered_postfix_client_restrict.stdout` expression (Ansible 2.19+ rejects string-as-bool; only surfaces on a 2nd converge where postfix already has client_restrictions set, masking on initial-apply via length==0 short-circuit)
- fixed README Technical Dependencies section: Python3.8 -> Python 3.9+, Ansible 2.12+ -> Ansible 2.16+, python-def typo -> python3-dnf, libselinux-python -> python3-libselinux (matches meta/main.yml min_ansible_version 2.16.1 and current RHEL 9 default Python)
- fixed templates/etc/aide.conf.j2 for aide >= 0.18 compatibility (addresses public issue #161): renamed `database=` to `database_in=` (input directive renamed in aide 0.18); removed `verbose=5` directive (replaced by log_level/report_level in aide 0.18). `file:` URL prefix retained on database_in / database_out / report_url (plain paths are rejected by aide >= 0.18). RHEL-09-651020 / RHEL-09-651025 templates affected; previously caused `aide --init` rc=17 with "unexpected character: ':'" on RHEL 9.8 / aide-0.19.2 hosts.
- made templates/etc/aide.conf.j2 version-gated to support both AIDE < 0.18 (legacy `database=`, `verbose=5`) and AIDE >= 0.18 (`database_in=`, no verbose). Adds a post-install `package_facts` re-gather + `discovered_aide_version` set_fact in the RHEL-09-651010 block (`tasks/Cat2/RHEL-09-651xxx.yml`); `vars/main.yml` gets a safe `discovered_aide_version: '0.18'` default so the template renders correctly even when 651010 is disabled. `file:` URL prefix retained in both branches. Restores RHEL 9.0-9.3 (aide 0.16.x) host coverage while keeping the aide-0.18+ fix from the previous entry.

- templates/etc/aide.conf.j2 also drops the upcoming `+S` deprecation warning by emitting `+growing` for AIDE >= 0.18 in the ALL and FIPSR rule definitions; renamed the `CONTENT_EX` rule alias to `EXTCONTENT` throughout the template (no functional change; both identifiers are valid AIDE variable names).

- migrated remaining bare `ansible_*` variable references to `ansible_facts['name']` form across defaults/main.yml, tasks/Cat1/RHEL-09-6xxxxx.yml, tasks/Cat2/RHEL-09-251xxx.yml, tasks/Cat2/RHEL-09-252xxx.yml, tasks/main.yml, tasks/prelim.yml, and vars/main.yml (ahead of upcoming Ansible deprecation of the flat fact namespace).

- fixed tasks/main.yml connecting-user password assert: the register var captured by the shell task and the var referenced in the assert task now agree (`discovered_ansible_user_password_set`); previously the assert referenced a different register name, so the assert was effectively unreachable.
- renamed 2 further AUDIT-named sub-tasks that modified state to PATCH (read-only contract): RHEL-09-232260 "/ scan" -> "/ relabel" (`restorecon -v`, changed_when:true) and RHEL-09-611160 "get state" -> "set driver" (`opensc-tool --set-conf-entry`, changed_when:true). Both invoked state-mutating commands under an `| AUDIT |` name, so `--tags AUDIT` / `--check` runs silently relabeled SELinux contexts or rewrote the opensc card-driver config. The read-only first sub-task of each control (find scan / get-conf-entry, changed_when:false) remains AUDIT.
- QA hygiene sweep (pre-existing defects surfaced by full QA, not from the V2R7 carry-forward): fixed RHEL-09-271100 toggle typo `mrhel_09_271100` -> `rhel_09_271100` (the control was unmanageable and referenced an undefined var in `when:`); fixed RHEL-09-231030 WARN sub-task name mislabeled as RHEL-09-231025 (tasks/Cat3/RHEL-09-2xxxxx.yml); restored RHEL-09-411060 identifiers `SV-258051r991589_rule` + `V-258051` on the consolidated 411060/411065 task (the V2R8 bump had wrongly duplicated 411065's `SV-258052`/`V-258052` in their place, dropping 411060's own SV/V tags); removed unused `Remount_var_log` handler (no /var/log mount-option control notifies it); fixed `templates/etc/resolv.conf.j2` optional-DNS path (loop var `{{ domains }}`, interpolated `options {{ rhel9stig_resolv_dns_options }}`); README typo fixes (compliant, has, controls/needs); aligned molecule QuickStart README to public-safe RHEL9-STIG naming.

- updated the audit binary source in `vars/audit.yml` to the krameff goss fork and bumped the downloaded goss release `v0.4.8` -> `v0.5.0` (with the krameff v0.5.0 sha256 checksums), matching the paired RHEL9-STIG-Audit and the sibling Lockdown roles (Private-RHEL9-CIS, Private-RHEL10-STIG); the previous `goss-org/goss` v0.4.8 download no longer matched the audit content
- Corrected the goss binary link in `README.md` and `molecule/README_Molecule_QuickStart.md` from `goss-org/goss` to the krameff fork (`krameff/goss`), matching the migrated audit binary source (the prose links were missed when the goss source moved to krameff)

Public community issue fixes (July 2026):
- RHEL-09-411080 / 411085 / 411090 / 412045 / 611030: fixed the `Authselect_enable_faillock` handler, which used `ansible.builtin.command` with a shell pipe (`authselect current | grep failock`) - the pipe was passed as a literal argument so the grep never ran, and `failock` was misspelled. Rewrote it as `ansible.builtin.shell` with `set -o pipefail` and the correct `faillock` match so the authselect faillock feature state is detected reliably before enabling it (addresses #166; thank you @seanlongcc).
- RHEL-09-431016 / 432015 / 432020 / 432025 / 432030: the sudoers-file loops referenced `prelim_sudoers_files.files` and `item.path`, but the PRELIM task registers an `ansible.builtin.command` result (which exposes `.stdout_lines`, not `.files`), so every consuming task silently skipped. Switched the consumers to `prelim_sudoers_files.stdout_lines` and `item`, and added `rhel_09_431016` to the PRELIM task run condition so the list is populated for 431016 as well (addresses #168; thank you @mbc3).
- RHEL-09-212020: the control set `set superusers=` in `/etc/grub.d/01_users` but left the `password_pbkdf2 root ${GRUB2_PASSWORD}` line bound to `root`, so a non-root `rhel9stig_grub_superuser` ended up with no bootloader password. Added a `replace` that aligns the `password_pbkdf2` user to `rhel9stig_grub_superuser` (guarded on `rhel9stig_set_bootloader_password`) (addresses #170; thank you @mbc3).
- RHEL-09-611195 / 611200: stopped commenting out `ExecStart`/`ExecStartPre` in the RPM-owned base units `/usr/lib/systemd/system/{emergency,rescue}.service`, which made `RHEL-09-214030` (`rpm -Va` integrity) report those files. The controls now deploy a proper systemd override drop-in (templated `emergency.service.conf` / `rescue.service.conf` with an `ExecStart=` reset followed by the sulogin `ExecStart`) under `/etc/systemd/system/*.service.d/`, leaving the vendor unit files untouched - satisfying both the 611195/611200 check and 214030 (addresses #172; thank you @mbc3).
- RHEL-09-252035: the `/etc/resolv.conf` template sub-task fired whenever `discovered_dns_nm_set` was defined (which it almost always was once 252040 had run), overwriting a systemd-resolved-managed `resolv.conf` and breaking its symlink. Restricted it to NetworkManager DNS modes `none`/`unmanaged` so systemd-resolved-managed hosts are left alone (addresses #173; thank you @mbc3).

## Based on STIG V2R7 - 2026 May QA Final updates

- Renamed 6 AUDIT-named tasks that modified state to PATCH (read-only contract). Tasks named `| AUDIT |` must not invoke modifying modules; `--tags AUDIT` and `--check` runs were silently mutating state. Affected: RHEL-09-215105 "Add required pmod files" (template), RHEL-09-232045 "update permissions" (file with mode/owner), RHEL-09-251030 (lineinfile to /etc/firewalld/firewalld.conf), RHEL-09-411090 "no authselect" both password-auth and system-auth variants (lineinfile), RHEL-09-412035 "create file if absent" + "Edit file if present" (template + lineinfile). The 411090 password-auth task name suffix also disambiguated to "password-auth no authselect" so it no longer collides with the system-auth sibling.
- `set -o pipefail` added to 25 single-line `ansible.builtin.shell:` tasks with piped commands across `tasks/prelim.yml` (10) and `tasks/Cat2/RHEL-09-{212,213,214,232}xxx.yml` (15). All converted to the multi-line block-scalar shell form matching the existing convention in `tasks/parse_etc_passwd.yml`, `tasks/pre_remediation_audit.yml`, and `tasks/post_remediation_audit.yml`. Without pipefail, early-pipeline failures (e.g. grep rc=2 from a missing file) were masked by the final command's rc=0 and the failed_when conditions never tripped, allowing silently corrupt registered variables.
- PRELIM NetworkManager DNS state task: `failed_when:` accepts rc=2 (file absent) in addition to rc=0/1. Required follow-up to the `set -o pipefail` change because grep's rc=2 (NetworkManager.conf missing on minimal containers) now propagates through the pipeline instead of being masked by sed's rc=0. On systems without NetworkManager.conf the task now succeeds with an empty stdout, matching the pre-pipefail behavior.
- `no_log: true` added to 4 tasks that handle shadow-file content or lock accounts: RHEL-09-411015 AUDIT (awk on /etc/shadow for pass-max-days), RHEL-09-611080 AUDIT (awk on /etc/shadow for 24-hour restriction), RHEL-09-671015 AUDIT (cat/grep on /etc/shadow for non-FIPS hashes), RHEL-09-611155 PATCH (`ansible.builtin.user password_lock` looping empty-password accounts). Prevents password hash leakage in verbose Ansible output and Ansible logs.
- Lint
- Alignment
- dup control removed
- /var check fixed - typo
- ordering updated
- fixed conditionals and dconf logic
- removed committed .DS_Store artifact
- container detection now covers community.docker.docker connection plugin
- CONTRIBUTING.md branding aligned to Ansible-Lockdown (hyphen)
- README Twitter URL migrated to x.com
- Rocky vars now define rhel9stig_rule_enable_repogpg override (parity with RedHat/AlmaLinux/OracleLinux)
- typo fix in is_container.yml comment for rhel_09_232255 (rrhel9stig_ -> rhel9stig_)
- ansible_vars_goss template now outputs rhel_09_271095 toggle (audit test was using zero/empty value)
- register: moved after failed_when: in 232xxx and 271xxx bundle tasks (per Lockdown convention)
- absolute file modes converted to relative notation in tasks/main.yml and 232xxx
- RHEL-09-433016 fapolicy audit failed_when tolerates rc=127 when fapolicyd-cli is absent
- Firewalld_reload and Restart_NetworkManager handlers now skip in containers
- molecule default scenario added for local QA testing (Rocky 9 docker)
- galaxy.yml removed (not required for private repo)
- is_container.yml cleaned up - removed 4 orphan TMUX entries (412010/412015/412025/412030 no longer in defaults)
- is_container.yml inline per-control comments stripped for consistency
- is_container.yml controls grouped by STIG ID prefix with section headers (211xxx, 212xxx, etc.)
- molecule scenarios: remove yaml stdout_callback (incompatible with ansible-core 2.19 + community.general 9.4.0)
- molecule ubi scenario added for redhat/ubi9 cross-image testing alongside the default rockylinux9 scenario
- molecule images switched to multi-arch ubi-init variants (rockylinux/rockylinux:9-ubi-init, redhat/ubi9-init:latest) - native arm64 on Apple Silicon, systemd as PID 1 without a Dockerfile
- molecule ubi prepare stubs /etc/audit, /etc/audit/rules.d, /etc/aide, /etc/aide/aide.conf.d since those packages are subscription-gated in public UBI repos
- defaults/main.yml documentation improved - added WARNING block on variable precedence, richer comments for setup_audit/run_audit/get_audit_binary_method/audit_content/disruption_high, exposed change_requires_reboot
- defaults/main.yml list vars indented with 2-space sequence style for consistency
- devel_pipeline_validation.yml IAC_BRANCH if-else block normalized to 2-space indent (matches main_pipeline_validation.yml)
- export_badges_private.yml dead conditional removed (referenced github.event_name == 'schedule' but no schedule trigger is defined)
- tasks/main.yml connecting-user check: fixed undefined variable rhel10stig_playbook_user -> rhel9stig_playbook_user and stray trailing quote in task name
- rsyslog remote-server var aligned end-to-end (defaults rhel9stig_rsyslog_remote_server_ip; legacy lineinfile, rainerscript template, and audit bridge updated to match)
- tasks/prelim.yml authselect prelim task: replaced undefined dict ref rhel9stig_authselect['custom_profile_name'] with scalar rhel9stig_authselect_custom_profile; corrected duplicated STIG IDs in name (411080|411080|411090 -> 411080|411085|411090) and when condition (411085 or 411085 or 411090 -> 411080 or 411085 or 411090)
- tasks/Cat3/*.yml: replaced CAT2 tag with CAT3 on all 15 Cat3 controls (selective `--tags CAT3` runs were silently empty)
- tasks/Cat2/RHEL-09-653xxx.yml: 653025 task tag corrected from RHEL-09-653055 to RHEL-09-653025
- tasks/Cat2/RHEL-09-654xxx.yml: 654245 shadow-audit task now uses rhel_09_654245 toggle and RHEL-09-654245 tag (previously both pointed at 654240)
- Task name titles aligned verbatim to V2R7 XCCDF for 12 controls where the role title was inverted, cross-pasted from an adjacent rule, contained discussion text, or otherwise diverged: 213090 (storage->disable storing), 231170 (noexec->nosuid), 252015 (chrony package->chronyd service), 271080 (idle-delay->lock-delay), 431020 (SELinux targeted policy->faillock tally directory context), 611180 (pcsc-lite package->pcscd service), 651020/651025 (file integrity tool->cryptographic mechanisms audit tools), 214025 (locally installed packages->all software repositories), 251035 (discussion text->PPSM CAL rule title), 291010 (discussion text->disable USB mass storage), 411015 (added scope qualifiers removed)
- RHEL-09-214025 find repo files task: removed use_regex:true (incompatible with glob pattern *.repo); the find module was silently returning zero files due to "nothing to repeat at position 0" regex error, leaving the gpgcheck=1 replace loop with an empty list. CAT-1 control now executes correctly.
- RHEL-09-214025 Set gpgcheck task: path: "{{ item }}" -> path: "{{ item.path }}" (find returns stat dicts, not path strings); regexp tightened from ^gpgcheck (which matched only the word "gpgcheck" and left "gpgcheck=0" partially replaced as "gpgcheck=1=0") to ^gpgcheck\s*=.*$ to replace the full key=value line per the XCCDF fix-text. Surfaced by molecule failure once the find no-op was fixed.
- RHEL-09-611195/611200 copy service file: added force:false to the copy task that clobbered the lineinfile-edited drop-in on every converge. Goss audit was flipping these two controls from pass to fail between converges because the copy ran before the lineinfile re-edit. Audit state now stable run-to-run.
- RHEL-09-271065 ini_file: added no_extra_spaces:true so the dconf drop-in writes idle-delay=uint32 600 (no spaces around =) per dconf format convention, matching the audit goss content regex.
- RHEL-09-231085 when-toggle alignment: parent block when: was rhel_09_231080 (gated by sibling control's toggle); corrected to rhel_09_231085 so the control honors its own toggle.
- RHEL-09-653015 task name: added trailing period to align verbatim with V2R7 XCCDF title.
- RHEL-09-432035 task name: changed outer YAML quoting from double to single to preserve XCCDF's literal "su" double-quoted command name (was 'su' single-quoted).
- RHEL-09-271105 AUDIT sub-task: changed gsettings set -> gsettings get (the discovery task was destructively writing the value before register could capture state).

## Based on STIG V2R7 - 05 Jan 2026 - May 26 update for public release

Public issue #154 addressed thanks to @PrymalInstynct
Public issue # 157 and #158 addressed thanks to @hectoralicea
names updated to show PATCH/AUDIT where needed.
octal mode change dto symbolic
typo updates
tidy up var naming convention - prelim, discovered and unique naming
remove unused variables
connecting user test updated
vars moved to task rather than on blocks

### Initial

Linting
company name alignment
ssh variables separated so easier to override
multiple control updated to iprove remediation

RuleID updates to all plus comments

Cat I
- 211010 - RuleID updated - updated supported OS version minimum
- 211045 - Rewritten to use drop in file replacement
- 212020 - RuleID updated
- 214025 - RuleID updated
- 215060 - RuleID updated and control with conditional
- 671010 - updated to add Grubby fips enabled
- 672020 - RuleID updated

Cat II

- 213010 - moved to drop in file
- 213015 - moved to drop in file
- 213020 - moved to drop in file
- 213025 - moved to drop in file
- 213030 - moved to drop in file
- 213035 - moved to drop in file
- 213070 - moved to drop in file
- 213075 - moved to drop in file
- 213080 - moved to drop in file
- 213085 - wont run if 213040 is true
- 213090 - wont run if 213040 is true
- 213095 - wont run if 213040 is true
- 213100 - wont run if 213040 is true
- 213105 - moved to drop in file
- 214030
- 215035 - no longer rsh-server now disable epel - new variable option
- 215045
- 215101
- 231105
- 231110
- 231115
- 231120
- 231200 - excluded vfat filesystem mount from search
- 232040 - Added group and change mode to symbolic
- 232240 - changed to capture any system user greater than UID 999
- 252040 - Extended variable option for NetworkManager DNS options default none
- 251035 - moved to drop in file
- 253010 - moved to drop in file
- 253015 - moved to drop in file
- 253020 - moved to drop in file
- 253025 - moved to drop in file
- 253030 - moved to drop in file
- 253040 - moved to drop in file
- 253045 - moved to drop in file
- 253050 - moved to drop in file
- 253055 - moved to drop in file
- 253060 - moved to drop in file
- 253065 - moved to drop in file
- 253070 - moved to drop in file
- 253075 - moved to drop in file
- 254010 - moved to drop in file
- 254105 - moved to drop in file
- 254020 - moved to drop in file
- 254025 - moved to drop in file
- 254030 - moved to drop in file
- 254035 - moved to drop in file
- 254040 - moved to drop in file
- 255100
- 255115 - added owner and group
- 255130
- 271065 - updated value to 10mins from 15min
- 411115 - Removed
- 412075 - Removed
- 412080 - changed timeout to 10mins
- 431016
- 432025
- 611160
- 611170
- 611195 - rewrite - drop in file
- 611200 - rewrite - drop in file
- 611190 - rewritten to have check no longer manual
- 652025 - Improved test
- 652055 - rewritten and rainer script option added
- 653040
- 653090
- 653110
- 654101
- 654015
- 654020
- 654025
- 654065
- 654070
- 654075
- 654080
- 654096 - now 654097
- 654205
- 654210
- 654260 - removed

## Based on STIG V2R5 07 August 2025 - Feb26 updates
- 611160 updated
- 232190 updated
- 232195 updated
- company title update
- audit improvements


## 2.5.0 Based on STIG V2R5 07 August 2025

- added extra options and explanation for audit component
- updated aide checks
- fixed v2.19 compliance and conditionals

- Removed Requirements
  - RHEL-09-255025
  - RHEL-09-255055
  - RHEL-09-255060
  - RHEL-09-653115
  - RHEL-09-672025

- Added Requirements
  - RHEL-09-654096 - New rule to audit

- RuleID update for all listed
  - RHEL-09-212020
  - RHEL-09-213010
  - RHEL-09-213015
  - RHEL-09-213020
  - RHEL-09-213025
  - RHEL-09-213030
  - RHEL-09-213035
  - RHEL-09-213040
  - RHEL-09-213070
  - RHEL-09-213075
  - RHEL-09-213080
  - RHEL-09-213105
  - RHEL-09-251045
  - RHEL-09-253010
  - RHEL-09-253015
  - RHEL-09-253020
  - RHEL-09-253025
  - RHEL-09-253030
  - RHEL-09-253035
  - RHEL-09-253040
  - RHEL-09-253045
  - RHEL-09-253050
  - RHEL-09-253055
  - RHEL-09-253060
  - RHEL-09-253065
  - RHEL-09-253075
  - RHEL-09-254010
  - RHEL-09-254015
  - RHEL-09-254020
  - RHEL-09-254025
  - RHEL-09-254030
  - RHEL-09-254035
  - RHEL-09-254040
  - RHEL-09-215015
  - RHEL-09-215060
  - RHEL-09-215105
  - RHEL-09-231115
  - RHEL-09-232020
  - RHEL-09-232180
  - RHEL-09-232185
  - RHEL-09-232200
  - RHEL-09-232205
  - RHEL-09-251020
  - RHEL-09-251035
  - RHEL-09-252065
  - RHEL-09-432025
  - RHEL-09-432030
  - RHEL-09-611085
  - RHEL-09-611160
  - RHEL-09-611200
  - RHEL-09-651010
  - RHEL-09-651025
  - RHEL-09-652010
  - RHEL-09-652055
  - RHEL-09-653035
  - RHEL-09-653090
  - RHEL-09-653120
  - RHEL-09-654010
  - RHEL-09-654015
  - RHEL-09-654020
  - RHEL-09-654025
  - RHEL-09-654065
  - RHEL-09-654070
  - RHEL-09-654075
  - RHEL-09-654080
  - RHEL-09-654205
  - RHEL-09-654210
  - RHEL-09-654096
  - RHEL-09-654220
  - RHEL-09-672020

## 2.4.0 Based on STIG V2R4 02 April 2025

- 2025_October_Updates
  - Addresses issue #106, Thank you @ccravens
  - Addresses issue #116, Thank you @wdower
  - Addresses issue #127, Thank you @dsexton18
  - Addresses issue #128, Thank you @padili-metrostar

- RuleID update for all listed
  - RHEL-09-212020 - ID
  - RHEL-09-212045 - title and requirements
  - RHEL-09-215060 - ID
  - RHEL-09-215101 - New control to install postfix
  - RHEL-09-232040 - ID and updated
  - RHEL-09-232200 - check files only
  - RHEL-09-232205 - ID
  - RHEL-09-255045 - ID
  - RHEL-09-255105 - All config files
  - RHEL-09-255110 - All config files
  - RHEL-09-255115 - title and requirement
  - RHEL-09-411045 - ID
  - RHEL-09-431016 - New control selinux
  - RHEL-09-611205 - rule removed
  - RHEL-09-232265 - rule removed
  - RHEL-09-654025 - ID updated
  - RHEL-09-671095 - ID updated

## 2.3.0 Based on STIG V2R3 Jan28 2025

- RuleID Updates
- CCI Updates
- package removals/additions now don't skip if package present or not but run through giving correct state
- Upgraded several control to disruption_high
- authselect updates for faillock related controls
- var dictionaries renamed to allow easier overriding of variables
- RHEL-09-672010 - Becomes RHEL-09-215100
- RHEL-09-672020 - moved to CAT1 and approach changed to remediate inline with documentation
- RHEL-09-672030 - removed
- RHEL-09-171011 - Added
- RHEL-09-232103 - Added
- RHEL-09-232104 - Added
- RHEL-09-251025 - Added firewalld reload as issues seen for new connections
- RHEL-09-255064 - Added
- RHEL-09-255070 - Added
- RHEL-09-433016 - Added fapolicyd aiding rules and testing - new var rhel9stig_allow_fapolicy_updates
- RHEL-09-610205 - title update
- RHEL-09-652035 - removed
- RHEL-09-653110 - added audit.rules
- RHEL-09-653130 - moved to 653xxx as 652035 no longer present
- RHEL-09-672035 - removed
- RHEL-09-672040 - removed
- RHEL-09-672045 - moved to 215105

## 2.2.0 Based on STIG V2R2 Oct24 2024

- RuleID updates
- NIST ID updates
- tmux no longer required removed controls:
  - RHEL-09-412010
  - RHEL-09-412015
  - RHEL-09-412020
  - RHEL-09-412025
  - RHEL-09-412030
- RHEL-09-611085 - enhance with sudoers nopasswd exclude list
- RHEL-09-412035 - Changed tmout to be consistent across STIGS.
- lint files updated
- new lint layout
- file mode changed to symbolic for greater idempotency
- Aide logic rewritten
- nested variables removed and renamed
  - aide
  - auditd

Many rules now linked with nist and CCI (not on official revision history)

## 2.1.0 Based on STIG V2R1 Jul24 2024

- Every control ruleid updates due to STiG new CMS
- Removed as no longer required
  - RHEL-09-211025
  - RHEL-09-611016
  - RHEL-09-611020
- Following updated NIST relationships
  - RHEL-09-653010
  - RHEL-09-213020
  - RHEL-09-214010
  - RHEL-09-214015
  - RHEL-09-214020
  - RHEL-09-214025
  - RHEL-09-215010
  - RHEL-09-215075
  - RHEL-09-653015
  - RHEL-09-654215
  - RHEL-09-654220
  - RHEL-09-654225
  - RHEL-09-654230
  - RHEL-09-654235
  - RHEL-09-654240
  - RHEL-09-252010
  - RHEL-09-252015
  - RHEL-09-252020
  - RHEL-09-255035
  - RHEL-09-255045
  - RHEL-09-255100
  - RHEL-09-271045
  - RHEL-09-271050
  - RHEL-09-271055
  - RHEL-09-271060
  - RHEL-09-654245
  - RHEL-09-411010
  - RHEL-09-411015
  - RHEL-09-411050
  - RHEL-09-412010
  - RHEL-09-432015
  - RHEL-09-432025
  - RHEL-09-432035
  - RHEL-09-611010
  - RHEL-09-611040
  - RHEL-09-611050
  - RHEL-09-611055
  - RHEL-09-611060
  - RHEL-09-611065
  - RHEL-09-611070
  - RHEL-09-611075
  - RHEL-09-611080
  - RHEL-09-611085
  - RHEL-09-611090
  - RHEL-09-611095
  - RHEL-09-611100
  - RHEL-09-611110
  - RHEL-09-611115
  - RHEL-09-611120
  - RHEL-09-611125
  - RHEL-09-611130
  - RHEL-09-611135
  - RHEL-09-611140
  - RHEL-09-611145
  - RHEL-09-611150
  - RHEL-09-611160
  - RHEL-09-611165
  - RHEL-09-611170
  - RHEL-09-611175
  - RHEL-09-611180
  - RHEL-09-611185
  - RHEL-09-631010
  - RHEL-09-671015
  - RHEL-09-671025
  - RHEL-09-291010
  - RHEL-09-291015
  - RHEL-09-291020

## 1.3.0 Based on STIG V1r3 Jan24 2024

- RuleIDs updated
  - RHEL-09-212045
  - RHEL-09-213060
  - RHEL-09-215060
  - RHEL-09-255025
  - RHEL-09-255030
  - RHEL-09-255035
  - RHEL-09-255040
  - RHEL-09-255045
  - RHEL-09-255050
  - RHEL-09-255055
  - RHEL-09-255080
  - RHEL-09-255085
  - RHEL-09-255090
  - RHEL-09-255095
  - RHEL-09-255100
  - RHEL-09-255130
  - RHEL-09-255135
  - RHEL-09-255140
  - RHEL-09-255145
  - RHEL-09-255150
  - RHEL-09-255155
  - RHEL-09-155160
  - RHEL-09-255165
  - RHEL-09-255170
  - RHEL-09-255175

- RHEL-09-255070 removed as duplicate of 255075
  - RHEL-09-255075 updated

## 1.2.1 Based on STIG V1R2 Jan24 2024

- precommit updates
- issues
  - #12 thanks to @layluke
  - #13 thanks to @PoundsOfFlesh - some excellent items from PR
  - update audit summary output

## 1.2 Based on STIG V1R2 Jan24 2024

- control updates
- pre-commit updates
- rule IDs
- lint
- audit updates
- tag updates
- issues
  - #2
  - #3
  - #4

## 1.1 Based on STIG V1R1

Initial release
