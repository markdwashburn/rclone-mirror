# Setting up rclone-mirror

A one-way, read-only mirror of Google Drive into `~/GoogleDrive`, refreshed every 15 minutes.
All editing happens in the browser.

## 1. Install rclone
```bash
sudo -v ; curl https://rclone.org/install.sh | sudo bash
rclone version
mkdir -p ~/.config/rclone   # so the config goes to ~/.config/rclone/rclone.conf
```

## 2. Create a Google OAuth client
rclone's shared client ID is being retired during 2026, so use your own
(see "Making your own client_id" at <https://rclone.org/drive/>):
1. In the Google Cloud Console, create a project and enable the **Google Drive API**.
2. Set up the OAuth consent screen: user type **External**.
3. Under Data Access, add only `https://www.googleapis.com/auth/drive.readonly`.
4. Under Audience, add yourself as a test user.
5. Create an OAuth client of type **Desktop app**. Keep the ID and secret out of this repo.
6. Under Branding, set the home page, privacy policy and terms of service links to this
   site, and add the site's domain as an authorized domain. Leave the logo empty.
7. Under Audience, **publish the app**. In Testing mode, sign-ins expire after 7 days.

## 3. Create the rclone remote
Run `rclone config`: new remote `gdrive-ro`, type **drive**, your client ID and secret,
scope **`drive.readonly`**, no service account, browser sign-in, not a Shared Drive.

Then add this line to the `[gdrive-ro]` section of `~/.config/rclone/rclone.conf`:
```ini
export_formats = md,xlsx,pdf
```
Check which formats each Google file type supports with `rclone backend exportformats gdrive-ro:`.

## 4. Measure before downloading
```bash
rclone size gdrive-ro: --fast-list   # Docs/Sheets/Slides count as size -1
rclone lsf -R gdrive-ro: --fast-list | awk -F/ 'length($NF) > 140' | head
```
The second command lists file names longer than an eCryptfs-encrypted home folder allows.

## 5. First sync
`rclone sync` deletes local files that aren't in Drive, so use a new, empty folder:
```bash
mkdir ~/GoogleDrive
rclone sync gdrive-ro: ~/GoogleDrive --fast-list --dry-run -v
rclone sync gdrive-ro: ~/GoogleDrive --fast-list -v --progress
```

## 6. Sync every 15 minutes
`~/.config/systemd/user/gdrive-mirror.service`:
```ini
[Unit]
Description=One-way mirror of Google Drive to ~/GoogleDrive
After=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/bin/rclone sync gdrive-ro: %h/GoogleDrive --fast-list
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
systemctl --user daemon-reload
systemctl --user enable --now gdrive-mirror.timer
systemctl --user list-timers
journalctl --user -u gdrive-mirror
```

## 7. Keep AI assistants from editing the mirror (optional)
In `~/.claude/settings.json`, merged into the existing settings:
```json
{ "permissions": { "deny": ["Edit(~/GoogleDrive/**)"] } }
```

## Checks
- `rclone touch gdrive-ro:write-test.txt` must fail: the remote is read-only.
- Edit a Doc in the browser, run `systemctl --user start gdrive-mirror`, and check the local copy changed.
- Change a local file, sync, and check the change is gone.
