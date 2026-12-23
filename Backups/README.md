# Mac backup configuration and recovery

Updated: 24 December 2026, NZDT. This describes the installed configuration on `dmb-iMac27`, home folder `/Users/dmbuckle`. Historical verification results below are not a guarantee that subsequent backups succeeded.

**Maintenance issue resolved on 23 December 2026:** exit code **11** was caused by a stale shared lock from an interrupted upload on this Mac, last refreshed on 22 December at 17:36 NZDT. Its owner PID was no longer running. The unchanged lock was rechecked and removed using ordinary `restic unlock`, without force-unlocking or overriding a live owner. The full integrity-check, retention and prune routine then completed successfully at **13:24:51 NZDT**. A subsequent remote check found **zero locks** and all **ten production snapshots/source histories** still present; the normal scheduled command returned 0. These are dated verification results, not a guarantee about future runs.

## 1. What is protected

There are two independent systems:

- **Time Machine:** broad Mac backups to encrypted USB disk **Archive01**, with the original **Time Capsule** still configured as another destination.
- **Cloud backup:** restic creates encrypted, versioned backups of selected folders in **iCloud Drive**, using rclone as the transport. These are backup repositories, not ordinary document synchronisation.

The cloud allowlist is exactly these folders beneath `/Users/dmbuckle`:

- `Desktop`
- `Documents`
- `Pictures`
- `Account`
- `Money`
- `Health`
- `Passports`
- `Diary`
- `Family`
- `Heretage` — this is the actual folder spelling.

Each folder has a separate snapshot history, tagged `source:Desktop`, `source:Pictures`, etc. A snapshot normally restores **one source folder**, not all ten or the whole Mac. The selected folders occupied about 2.82 GiB when first configured; this changes over time.

**Not included in cloud backup:** the rest of the home folder, applications/system files, and portable USB working folders. Portable-drive selection remains pending. `/Volumes/SSD1TB dmb` was also confirmed excluded from Time Machine on 23 December. `iPhoneBackups` was previously excluded but was not present for that later check. Important files stored only on an excluded USB drive do not acquire protection merely because the Mac is backed up.

This README was moved from `~/Documents/Backups/README.md` to `~/dotfiles/Backups/README.md` on 24 December 2026. Its new location is outside the configured cloud source allowlist, so future edits are not included in the Documents cloud backup. A local Git commit is not an off-device backup; keep the recovery kit described below independently accessible. The controller, configuration and credentials also live outside the cloud allowlist.

## 2. Time Machine destinations

### Archive01

- Dedicated approximately 2 TB USB disk, intentionally erased for this purpose on 22 December 2026.
- Case-sensitive APFS with encryption enabled; do not use it as the only storage location for ordinary working files.
- Time Machine destination ID: `93E72E7C-0E4C-449D-B6BD-63FD21B28C6A`.
- APFS volume UUID: `E8FC627E-A5CD-4CB4-94C7-2ECCE9750DC6`.
- Mounted at `/Volumes/Archive01` when documented. It previously appeared as `/Volumes/Archive01 1`; mount suffixes and `diskN` identifiers can change.
- Latest observed backup: **23 December 2026, 11:44 NZDT**.

It need not remain connected continuously. Time Machine resumes its schedule when the Mac and unlocked disk are available. Wait for completion and eject safely before unplugging. It cannot capture every intermediate change made while disconnected.

### Time Capsule

- Original network destination retained; destination ID `8468C3FD-EE6E-4C01-A403-73262D75DEE1`.
- Uses legacy AFP. Its existing backup image was initially observed as unencrypted.
- Treat it as an additional legacy copy, not the only backup. Apple does not support AFP Time Capsule access in macOS 27 or later; a newer replacement Mac may need an older compatible Mac to access this history.

### Check or start a local backup

Use System Settings → General → Time Machine, or:

```zsh
tmutil destinationinfo
tmutil status
tmutil latestbackup -d "/Volumes/Archive01"
```

Use the actual current mount path. To request a backup specifically to the connected, unlocked Archive01:

```zsh
tmutil startbackup -d 93E72E7C-0E4C-449D-B6BD-63FD21B28C6A
```

Time Machine has its own retention and exclusions; the cloud policy below does not control it.

## 3. Cloud configuration and schedule

- Storage plan reported by the owner: **50 GB total**, not 50 GB guaranteed free.
- Production repository: `rclone:icloud:CriticalBackup/dmb-iMac27`.
- Actual iCloud Drive folder: `CriticalBackup/dmb-iMac27`.
- Snapshot host label: `dmb-iMac27-critical`.
- Tools: **restic 0.20.0**, **rclone 1.76.1**, official checksum-verified Intel Mac binaries.
- Controller interpreter: `/usr/local/bin/python3`; the installed tools are `darwin/amd64`. A replacement Apple Silicon Mac needs compatible tools/interpreter paths.
- Upload compatibility profile: **4 MiB target packs, one rclone backend connection for backups**. Pack size is a target, not a hard maximum.
- Maintenance exception: **pruning uses at least two backend connections**, as required by restic. The controller applies this exception only to prune operations; backup uploads remain at one connection.
- Retention: up to **30 daily and 12 monthly snapshots per source history**, applied by maintenance. This does not create snapshots for days when the Mac was unavailable or preserve every intermediate edit.

The user LaunchAgent `local.dmbuckle.critical-backup` runs at login/load and checks every **3,600 seconds**. Each source becomes due about **24 hours after its last successful backup**; there is no fixed daily clock time. Failed or missing sources are retried on subsequent checks. The Mac must be awake, logged in, online, and able to access its Keychain and source files. This agent does not wake the Mac.

After successful maintenance, the next attempt is due about a week later, following suitable successful source backups: repository metadata check, retention selection, then pruning. If maintenance has never succeeded or fails, subsequent eligible hourly checks can attempt it again. A targeted `retry` does not run maintenance. Pruning removes unreferenced backup data; do not invoke it as an initial troubleshooting step.

Free space is normally read using macOS `brctl quota`, only when the native account matches the configured backup account. The controller falls back to provider quota reporting, then a recent manually confirmed capacity. Manual capacity expires after seven days if automatic checks are unavailable. Capacity checks reserve headroom rather than filling the account.

The Pictures preflight requires **Photos to be closed**. The owner confirmed that iCloud Photos is not used and originals are on this Mac. If that changes, download originals and review coverage: cloud-only originals are not guaranteed to be in a filesystem backup. Close Photos before a backup/restore and leave it closed during the operation.

## 4. Important local files

Paths beginning with `~` mean the home folder:

- `~/bin/critical-backup` — controller and supported commands.
- `~/.config/critical-backup/config.json` — source allowlist, repository, schedule and transport settings; no password values.
- `~/Library/LaunchAgents/local.dmbuckle.critical-backup.plist` — hourly LaunchAgent.
- `~/Library/Application Support/CriticalBackup/tools/` — bundled restic/rclone.
- `~/Library/Application Support/CriticalBackup/rclone.conf` — encrypted rclone configuration; protect it.
- `~/Library/Application Support/CriticalBackup/state.json` — per-source success times, errors and verification records.
- `~/Library/Application Support/CriticalBackup/scheduler.log` and `scheduler-error.log` — active scheduler output, emptied in place on 24 December and restricted to owner-only access.
- `~/Library/Application Support/CriticalBackup/diagnostics/` — location for new redacted failure diagnostics. Historical Desktop, Documents, Pictures, maintenance and controller error JSON files were moved into the archive described below; their absence here after rotation is expected.
- `~/Library/Application Support/CriticalBackup/repository-lock-resolution.json` — audit of stale-lock validation, safe removal, integrity check and retained source histories.
- `~/Library/Application Support/CriticalBackup/archives/` — private timestamped archives of logs and historical state records.
- `~/Library/Application Support/CriticalBackup/tests/test_critical_backup.py` — isolated regression tests.

Diagnostics reduce credential exposure, but still review logs for private filenames/account details before sharing. Do not share rclone configuration dumps, passwords, cookies, tokens, verification codes or Keychain contents.

### Log and state archive: 24 December 2026

Archive: `~/Library/Application Support/CriticalBackup/archives/logs-state-20261224-091049+1300.tar.gz`, created at **09:10:49 NZDT**. This was a one-time local rotation, not a newly configured automatic retention policy.

The archive contains **14 original files** plus `rotation-manifest.json`, whose entries record each original file's byte count, SHA-256 digest and rotation action:

- Copies of `state.json` and `repository-lock-resolution.json`; both live files were preserved unchanged.
- Pre-rotation `scheduler.log` and `scheduler-error.log`; the active files were emptied without replacing their filesystem objects, so future scheduler output can continue normally.
- Ten historical files removed from the active directory after byte-for-byte archive verification: `maintenance-repair-progress.log`, `pictures-retry-progress.log`, `pictures-repair-job.json`, `repository-lock-inspection.json`, `transport-probe.json`, and `diagnostics/Desktop.json`, `diagnostics/Documents.json`, `diagnostics/Pictures.json`, `diagnostics/controller-last-error.json`, `diagnostics/maintenance.json`.

Independent verification at **09:12:20 NZDT** passed the gzip CRC/read-through check, tar member safety and uniqueness checks, exact manifest membership, all 14 payload sizes and SHA-256 digests, and parsing of all ten archived JSON payloads. The archive and its file members are mode **0600**; the archive directory is **0700**. At verification, both active scheduler logs were empty and mode 0600, the ten rotated historical files were absent from their old locations, and both preserved live JSON files still matched their archived copies. Future successful backup operations can legitimately update live state and logs.

Archive SHA-256: `02fc76aa01a33ce0d84482c718b746b29dd19637608c56fc1a5a9ec764ca2323`.

To recheck the whole archive, use `shasum -a 256` with the quoted archive path and compare its output with the digest above; `gzip -t` with the same path checks the compressed stream. The embedded manifest allows per-file verification. These checks detect corruption; the manifest and this locally recorded digest are not an independently authenticated signature.

For historical investigation, list the archive with `tar -tzf` and the quoted archive path. If extraction is needed, use a **new empty owner-only directory**, not the live CriticalBackup directory. Do not overwrite live `state.json` with the historical copy: doing so would roll back scheduling and verification records. This archive is compressed, **not encrypted**, and remains outside the cloud source allowlist; it is not a recovery kit or a copy of repository data. Configuration, credentials, cache, scripts, scheduling and the remote repository were not changed by rotation or this verification.

## 5. Routine commands

Run these from your own Terminal:

```zsh
"$HOME/bin/critical-backup" status
"$HOME/bin/critical-backup" snapshots
```

`status` reports local records, not a fresh remote integrity check. It includes the last successful maintenance time, maintenance stage/status and any current recorded error. `snapshots` reads the production repository and lists snapshot IDs, times and source tags.

The following are alternatives: **run only the one you need**. They back up due/failed sources, force all selected sources, or retry just one, respectively:

```zsh
"$HOME/bin/critical-backup" scheduled
"$HOME/bin/critical-backup" run
"$HOME/bin/critical-backup" retry Pictures
```

Only exact configured source names are accepted for targeted retry. Unchanged files are deduplicated; `--skip-if-unchanged` may avoid creating another snapshot.

All controller commands currently take the same operation lock, including `status` and `disable`. **“Another backup operation is running” means the requested command did nothing, even if its return code is 0.** Wait and retry; inspect `state.json` and scheduler logs for progress meanwhile. Do not delete `run.lock` to force overlap.

Progress messages show bytes **processed**, not proof that uploads and snapshot finalisation have completed. Require a successful final result and a recent snapshot. Long initial uploads can take a substantial time. Ctrl-C interrupts a foreground operation and must not be treated as success.

To pause future cloud uploads use `disable`; to re-enable them later use `enable`. These are separate actions, not commands to run together:

```zsh
"$HOME/bin/critical-backup" disable
"$HOME/bin/critical-backup" enable
```

Disable does not abort a job already holding the lock. Enable requires an interactive confirmation, successful verification marker, readable sources and adequate capacity. Neither changes Time Machine.

Inspect launchd without restarting anything:

```zsh
launchctl print "gui/$(id -u)/local.dmbuckle.critical-backup"
```

If the agent is genuinely absent, load its existing plist once:

```zsh
launchctl bootstrap "gui/$(id -u)" "$HOME/Library/LaunchAgents/local.dmbuckle.critical-backup.plist"
```

Do not bootstrap repeatedly or force-restart a running upload. “Not running” between hourly invocations is normal; a recent nonzero last return code needs investigation.

## 6. Passwords and sign-in renewal

Keep these **outside this Mac too**, preferably in a password manager with independent recovery access:

1. **Backup recovery password:** decrypts the restic repository. Losing this and every surviving Keychain copy makes the cloud backup unrecoverable.
2. **Rclone configuration password:** decrypts the local rclone configuration, not the backup data itself.
3. **Archive01 encryption password:** needed to unlock the USB backup on another Mac.
4. Apple Account credentials and access to its trusted-device/2FA recovery process.

Local cloud credentials use the login Keychain service `local.dmbuckle.critical-backup`, with entries `repository-password`, `config-password`, `apple-id`, and `apple-password-obscured`. The obscured Apple password is reversible and must remain protected by Keychain. Do not print or export these values into logs.

iCloud authorisation normally needs renewal after about **30 days**. The controller warns after about 25 days. For renewal:

```zsh
"$HOME/bin/critical-backup" setup &&
"$HOME/bin/critical-backup" verify &&
"$HOME/bin/critical-backup" enable
```

Run each command only after the preceding one succeeds. Setup deliberately **disables uploads**, reuses existing backup passwords when available, and prompts privately for Apple sign-in/2FA. It requires the normal Apple Account password, not an app-specific password. Do not weaken account security settings to force access.

On an existing repository, use its **original backup recovery password**, even if a fresh installation calls the prompt “new”. A replacement password does not decrypt existing backups. If copying an existing encrypted rclone configuration, use its original configuration password too.

`verify` creates another isolated repository containing generated files, tests two versions and a restore, and checks production access. It is not a full read-verification of every production backup. Generated `dmb-iMac27-validation-*` and `dmb-iMac27-transport-test-*` folders remain in iCloud and use storage; review them separately before any cleanup. Never confuse them with production `dmb-iMac27`.

If automatic quota reporting is unavailable, record only a confirmed free amount in **GiB**, not the total plan size. For example, use the following only if at least 10 GiB is actually free:

```zsh
"$HOME/bin/critical-backup" capacity 10
```

## 7. Restore cloud files on this Mac

1. Close the application that owns the files; quit Photos for a photo-library restore.
2. List snapshots and choose the correct `source:` tag and date.
3. Restore into a **new folder**, never over the working original.

```zsh
"$HOME/bin/critical-backup" snapshots
"$HOME/bin/critical-backup" restore 658b8658 "$HOME/Recovered-Pictures-2026-12-22"
```

`658b8658` is the historically tested Pictures snapshot; replace it with the required ID from your listing. Retention may eventually remove it. The helper refuses an existing target directory.

The restored tree retains original paths, so expect files under something like `Recovered-Pictures-2026-12-22/Users/dmbuckle/Pictures/`. Check the restored files before copying anything back. Restored private files are no longer protected merely by repository encryption; keep the recovery folder private.

For Photos, restore the complete `.photoslibrary` package with Photos closed. Open Photos while holding Option to choose the restored library, and check images/albums before replacing a working library. Do not automatically enable iCloud Photos as part of recovery.

Repeat for each source snapshot needed. This cloud backup is **not** a bootable Mac image or a substitute for macOS installation.

## 8. Recovery if this Mac is lost or replaced

### Prepare now

Keep an independent recovery kit containing this README, the controller, source configuration, LaunchAgent and tool-version information. The controller/configuration live outside the cloud allowlist. Preserve the recovery passwords separately, not only beside encrypted backup files or in this Mac's Keychain.

### Preferred route: Archive01

1. Connect Archive01 and unlock it with its encryption password.
2. On a replacement Mac, install a compatible macOS if needed, then use Setup Assistant/Migration Assistant to restore from Time Machine.
3. For a few files, use Time Machine's browser instead and restore to a separate location where practical.
4. Check critical documents and photos before resuming normal work.

Time Machine does not create a bootable clone. A complete Archive01 restore drill has **not** been recorded as performed.

### Cloud route with the recovery kit

1. Install compatible Python, restic and rclone. Obtain official releases and verify checksums; do not assume the bundled Intel binaries work natively on another architecture.
2. Restore the helper and configuration. Review the Python shebang, absolute source paths and LaunchAgent paths for the new account; keep uploads disabled and do not load the agent yet.
3. Run `setup` privately, supplying the **existing** repository recovery password. Then use `snapshots` and `restore`; production does not need to be enabled to recover files.
4. Restore all wanted source snapshots to new folders, verify them, and only then review new source paths and enable scheduling.

### Cloud route without the helper

With official `restic` and `rclone` installed on PATH, use interactive `rclone config` to create an **iCloud Drive** remote named `icloud` for the original Apple Account, and enable **configuration-file encryption** using the configuration password option. Do not select rclone's `crypt` backend: the backup data is already encrypted by restic. Do not share the configuration summary.

If using an encrypted rclone configuration, privately supply its password through the environment so restic's rclone subprocess does not need to prompt:

```zsh
read -rs 'RCLONE_CONFIG_PASS?Rclone configuration password: '
export RCLONE_CONFIG_PASS
printf '\n'
REPOSITORY='rclone:icloud:CriticalBackup/dmb-iMac27'
restic -r "$REPOSITORY" -o rclone.connections=1 snapshots
```

Use rclone's default config location, or set `RCLONE_CONFIG` to the actual encrypted configuration file. Restic will ask privately for the **original repository password**. Choose a snapshot from the listing, then restore into a newly created private directory:

```zsh
read 'SNAPSHOT_ID?Snapshot ID from the listing: '
RECOVERY_DIR="$HOME/Recovered-Cloud-$(date +%Y%m%d-%H%M%S)"
mkdir -m 700 "$RECOVERY_DIR" &&
  restic -r "$REPOSITORY" -o rclone.connections=1 restore "$SNAPSHOT_ID" --target "$RECOVERY_DIR"
unset RCLONE_CONFIG_PASS
```

The conditional prevents restoring into a pre-existing directory if directory creation fails. Do not initialise, erase, prune or repair the production repository as a prerequisite to restoration.

## 9. Troubleshooting and verification history

- **HTTP 400 from iCloud / HTTP 500 from restic:** the initial Pictures backup failed while uploading encrypted data packs. The smaller, serialised upload profile succeeded. Keep the tested profile; do not reset credentials or erase snapshots as a first response.
- **`unknown state "authenticate"`:** the original helper accepted an empty 2FA answer. The installed helper explicitly drives rclone's prompt/continuation flow and rejects empty input. Use the installed helper rather than the old command sequence.
- **Photos open / cloud-only files / missing USB source:** resolve the stated condition, then use a targeted retry. A previous success timestamp does not mean current changes were captured.
- **Repository lock / exit 11:** inspect active jobs, lock timestamps, hostnames and owner PIDs before considering an unlock. A failed maintenance check does not by itself prove corruption; do not force-unlock or delete lock files while a writer/check may be active. The stale lock found on 23 December was removed only after its local owner was confirmed absent; the controller does not automatically force-unlock a repository.
- **`prune requires a backend connection limit of at least two`:** the controller now raises the connection minimum only for prune operations, while retaining the validated single-connection backup profile.
- **Successful source backups but maintenance failure:** source completion and retention/integrity maintenance are separate results. Check `status`, `state.json` and scheduler errors. A failed integrity or retention step stops maintenance before pruning. Successful maintenance clears its own resolved error, not an unrelated backup failure.
- **Logs look alarming:** retained diagnostic files and `last_alert` may be historical; compare timestamps with newer per-source success and restore-verification records.

Verified on 22 December 2026:

- Remote production snapshots existed for **all ten selected folders**.
- Pictures completed at **18:21:56 NZDT**, snapshot prefix **`658b8658`**, approximately **1.36 GB**.
- A representative real image restored from that snapshot matched the original exactly.
- Generated-data cloud tests included complete read-back integrity verification.
- **31 isolated regression tests passed.**

Additionally verified on 23 December 2026:

- A confirmed stale lock was removed without `--remove-all` or disabling locks on integrity/maintenance operations.
- Normal locked integrity checks, configured retention and pruning completed successfully.
- Zero repository locks remained, all ten production source histories were retained, and the scheduled command returned 0.
- **38 regression tests passed**, including lock-failure safety, prune-only connection handling and maintenance error reporting.

Additionally verified on 24 December 2026:

- The local log/state archive passed the integrity checks detailed in section 4.
- The archived state contains ten source records, all marked successful, and successful maintenance; its lock-resolution audit records zero remaining locks. These are historical local records, not a fresh query of remote snapshots or locks.
- No remote repository integrity check, restore test or backup was run as part of this archive verification.

These checks do not establish that every byte of every production snapshot has been read back, or that a full Mac/Photos-library restoration has been rehearsed. Repeat representative restores periodically and verify a full Time Machine recovery path before relying on it.

Regression tests, using generated local data rather than Apple account credentials:

```zsh
/usr/local/bin/python3 "$HOME/Library/Application Support/CriticalBackup/tests/test_critical_backup.py"
```

If modifying any backup script, update its line-2 timestamp in `# YYYY-MM-DD HH:MM` format, retain private permissions, run the regression tests, and perform a restore check after meaningful backup changes.

References: [Apple Time Machine guidance](https://support.apple.com/en-us/104984), [supported Time Machine destinations](https://support.apple.com/en-us/102423), [restic documentation](https://restic.readthedocs.io/en/stable/), and [rclone iCloud documentation](https://rclone.org/iclouddrive/).
