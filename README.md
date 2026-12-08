# rclone-mirror

A personal setup that keeps a **read-only local copy** of my own Google Drive on my Linux
computer, using [rclone](https://rclone.org/). It is not a public app or service: the Google
OAuth client behind it is used only by me, for my own account.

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
