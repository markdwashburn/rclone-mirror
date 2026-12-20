# Setting up rclone-mirror

A one-way, read-only mirror of Google Drive into `~/GoogleDrive`, refreshed every 15 minutes.
All editing happens in the browser. Folders you don't want on disk are left out with a
private filter file.

> **Keep secrets out of logs and chats.** `rclone.conf` holds your client secret and a
> refresh token that can read your whole Drive. Never paste it, or the output of
> `rclone config show` / `rclone config update`, anywhere. Both print the full remote,
> secrets included. If that happens, see [If a secret leaks](#if-a-secret-leaks).

## 1. Install rclone
```bash
sudo -v ; curl https://rclone.org/install.sh | sudo bash
rclone version
mkdir -p ~/.config/rclone   # without this folder, rclone may use ~/.rclone.conf instead
rclone config file          # should print ~/.config/rclone/rclone.conf
```

## 2. Create a Google OAuth client
rclone's shared client ID is being retired during 2026, so use your own
(see "Making your own client_id" at <https://rclone.org/drive/>):
1. In the Google Cloud Console, create a project and enable the **Google Drive API**.
2. Set up the OAuth consent screen: user type **External**. "Internal" is only offered
   to Google Workspace organizations, not personal accounts.
3. Under Data Access, add only `https://www.googleapis.com/auth/drive.readonly`.
4. Under Audience, add yourself as a test user.
5. Create an OAuth client of type **Desktop app**. Keep the ID and secret out of this repo.
6. Under Branding, set the home page, privacy policy and terms of service links to this
   site, and add the site's domain as an authorized domain. Leave the logo empty.
7. Under Audience, click **Publish app**. In Testing mode, sign-ins expire after 7 days.

Once Audience shows **Publishing status: In production**, you're done. You do **not** need
to complete Google's verification (or the Search Console domain check it may ask for).
That is only required for apps with more than 100 users. When you sign in, Google shows
"Google hasn't verified this app": click **Advanced → Go to rclone-mirror (unsafe)**.

## 3. Create the rclone remote
Run `rclone config` in a normal terminal. It is interactive, so it fails in tools that
can't take keyboard input. Answers: `n` (new remote), name `gdrive-ro`, type **drive**,
your client ID and secret, scope **`drive.readonly`** (option 2), no service account, no
advanced config, browser sign-in **y**, Shared Drive **n**.

The browser sign-in should ask only to *see and download* your Drive files. If it asks to
edit or delete, the scope is wrong.

Then open `~/.config/rclone/rclone.conf` in a text editor and add this line to the
`[gdrive-ro]` section. Don't use `rclone config update` for this: it signs in again and
prints your secrets.
```ini
export_formats = md,xlsx,pdf
```
rclone uses the first format each Google file type supports, giving Docs → `.md`,
Sheets → `.xlsx`, Slides and Drawings → `.pdf`. To check the formats on offer:
`rclone backend exportformats gdrive-ro:`. Forms (zip only) and Apps Script (json only)
match none of these formats; check the dry run in step 6 for how they are handled.

## 4. Choose what to leave out (private filter file)
Create `~/.config/rclone/gdrive-mirror-filter.txt` with `chmod 600`. **Don't commit it
here**: this repo is public, and the file names alone can reveal a lot. One rule per line,
with paths from the Drive root:
```text
# "- " = never copy to the mirror. /** = the folder and everything in it.
- /Some Private Folder/**
- /Another Folder/Subfolder/**
- /a single file.pdf
- /*[Pp]rivate*
```
`*` matches within one folder level, `**` across levels, and `[Pp]` matches either letter.
Use the file with **`--filter-from`**. `--exclude-from` expects bare patterns without the
`- ` prefix, so with this file it silently excludes nothing.

Excluded files stay in Drive (open them in the browser) and are never downloaded. A new
file is covered only if it lands in an excluded folder or matches a pattern, so keep
sensitive files inside excluded folders.

## 5. Measure before downloading
```bash
F=~/.config/rclone/gdrive-mirror-filter.txt
rclone size gdrive-ro: --fast-list --filter-from "$F"   # Docs/Sheets/Slides count as size -1
rclone lsf -R gdrive-ro: --fast-list --filter-from "$F" | LC_ALL=C awk -F/ 'length($NF) > 143' | head
```
The second command lists file names too long for an eCryptfs-encrypted home folder
(143 bytes). Add them to the filter file, or rename them in Drive.

To check that the filter works, run a keyword search on the kept file list:
```bash
rclone lsf -R --files-only gdrive-ro: --fast-list --filter-from "$F" | grep -iE 'word1|word2|word3' | head
```

## 6. First sync
`rclone sync` deletes local files that aren't in Drive, so use a new, empty folder:
```bash
F=~/.config/rclone/gdrive-mirror-filter.txt
mkdir ~/GoogleDrive
rclone sync gdrive-ro: ~/GoogleDrive --fast-list --filter-from "$F" --delete-excluded --modify-window 1s --dry-run -v
rclone sync gdrive-ro: ~/GoogleDrive --fast-list --filter-from "$F" --delete-excluded --modify-window 1s --progress
```
- `--delete-excluded` also removes any newly excluded files already in the mirror. It
  only affects `~/GoogleDrive`, never Drive.
- `--modify-window 1s` treats modification times less than a second apart as equal.
  Without it, every Google Doc, Sheet and Slides file is downloaded again on every run:
  Drive keeps times to the millisecond, but the exported copies are saved with whole
  seconds, so rclone always sees a difference.

The first sync can take hours. If it stops, run the same command again. When it has
finished, the same command with `--dry-run` should report nothing to copy or delete.

### Duplicate file names
Drive allows two files with the same name in one folder; a local folder doesn't. rclone
copies one of them and logs the rest as `Duplicate object found in source - ignoring`.
Which one it copies isn't defined, so the local copy may be the older version. To see them:
```bash
journalctl --user -u gdrive-mirror --since today -o cat | grep 'Duplicate object found'
```
Fix them in the browser by deleting or renaming one of each pair. The read-only remote
can't, and `rclone dedupe` needs write access.

## 7. Sync every 15 minutes
Enable this only **after the first sync has finished**, so two syncs never run at once.

`~/.config/systemd/user/gdrive-mirror.service`:
```ini
[Unit]
Description=One-way mirror of Google Drive to ~/GoogleDrive
After=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/bin/rclone sync gdrive-ro: %h/GoogleDrive --fast-list --filter-from %h/.config/rclone/gdrive-mirror-filter.txt --delete-excluded --modify-window 1s
```

`~/.config/systemd/user/gdrive-mirror.timer`:
```ini
[Unit]
Description=Mirror Google Drive every 15 minutes

[Timer]
OnBootSec=2min
OnUnitActiveSec=15min

[Install]
WantedBy=timers.target
```

```bash
systemd-analyze --user verify ~/.config/systemd/user/gdrive-mirror.{service,timer}  # silent = OK
systemctl --user daemon-reload
systemctl --user enable --now gdrive-mirror.timer
systemctl --user list-timers gdrive-mirror.timer
journalctl --user -u gdrive-mirror --since '-10min' --no-pager | tail -4
```
If the computer has been up for more than 2 minutes, enabling the timer starts a sync
straight away, so there's no need to run `systemctl --user start` yourself. While that sync
runs, `list-timers` shows `NEXT` as `-`. When it ends, the journal shows
`Finished gdrive-mirror.service` and `NEXT` shows a time 15 minutes later.

A user timer runs only while you're logged in. With an encrypted home folder, that's
also the only time `~/GoogleDrive` is available.

## 8. Keep AI assistants from editing the mirror (optional)
In `~/.claude/settings.json`, merged into the existing settings:
```json
{ "permissions": { "deny": ["Edit(~/GoogleDrive/**)"] } }
```

## Checks
- `rclone touch gdrive-ro:write-test.txt` must fail with `insufficientPermissions`:
  the remote is read-only.
- To see whether the timer is still syncing, look for a change you made on Drive, or run
  `systemctl --user list-timers gdrive-mirror.timer`. File dates in the mirror are Drive's
  modification times, not sync times: an old date only means the file hasn't changed on Drive.
- Edit a Doc in the browser, run `systemctl --user start gdrive-mirror`, and check the local copy changed.
- Change a local file, sync, and check the change is gone.
- Excluded files are absent: for each folder in the filter file, `ls` it under `~/GoogleDrive`
  and get "No such file or directory".
- Nothing left to do: a `--dry-run` of the step 6 sync, run after a timer sync, reports no
  files to copy or delete.

## If a secret leaks
If the client secret or token from `rclone.conf` ends up anywhere it shouldn't:
1. Remove the app's access at <https://myaccount.google.com/permissions>. This revokes the refresh token.
2. In the Cloud Console, delete the OAuth client (or add a new secret and delete the old one).
3. Create a new Desktop client, then run `rclone config` → `e` (edit) → `gdrive-ro` →
   enter the new ID and secret → refresh the token: **y** → sign in again.
