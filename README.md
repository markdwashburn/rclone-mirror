# rclone-mirror

A personal setup that keeps a **read-only local copy** of my own Google Drive on my Linux
computer, using [rclone](https://rclone.org/). It is not a public app or service: the Google
OAuth client behind it is used only by me, for my own account.

## Why
Google has no official Drive client for Linux. I wanted my Drive files on my Linux computer
for three reasons:
- **One copy, no duplicates.** I work on some Drive files with an AI assistant (Claude Code).
  A second, editable local copy would drift away from the one in Drive. A read-only mirror
  keeps Drive as the only place files change, and the local copy simply follows it.
- **A local backup.** The folders I choose are also kept as plain files on my own disk, and I
  can read them offline.
- **Control over what the assistant can see.** Anything an AI tool reads from a local folder
  can be sent to its provider's servers. The filter file leaves out folders with private
  information, so they never reach the disk and the assistant can't read or send them.

## What it does
- Signs in to Google Drive with the `drive.readonly` scope, so it can list and download files
  but cannot create, change or delete anything in Drive.
- Every 15 minutes, a systemd user timer runs a one-way `rclone sync` from Drive to a local
  folder. Google Docs, Sheets and Slides are exported as Markdown, Excel and PDF files.
- All editing happens in the browser. Local changes are overwritten at the next sync.
- A private filter file, kept outside this repository, leaves chosen folders out of the
  local copy entirely.

## Setup
See [docs/setup.md](docs/setup.md). Credentials are never stored in this repository.

## Policies
- [Privacy policy](privacy.md)
- [Terms of service](terms.md)
