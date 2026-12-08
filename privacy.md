# Privacy policy for rclone-mirror

*Last updated: 8 December 2026*

rclone-mirror is a personal tool. Its Google OAuth client is used by one person, its owner,
to access the owner's own Google Drive account. No other users are supported.

## Data accessed
With the read-only Google Drive scope (`drive.readonly`), rclone-mirror reads the names,
folders, metadata and contents of files in the owner's Google Drive. It cannot create,
modify or delete files in Google Drive.

## How the data is used and stored
- Files are downloaded to the owner's own computer, into an encrypted home folder, to keep
  a local, read-only copy.
- The owner may ask an AI assistant (Anthropic's Claude, through Claude Code) running on
  that computer to read some of the local files. When it does, the contents of those files
  are sent to Anthropic for processing.
- The data is not sold, used for advertising, or shared with anyone else.

## Google API Services User Data Policy
rclone-mirror's use and transfer of information received from Google APIs will adhere to
the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy),
including the Limited Use requirements.

## Retention and deletion
Local copies are kept only while the mirror is in use. To stop access, the owner deletes
the local folder and revokes the app at <https://myaccount.google.com/permissions>.

## Contact
Open an issue at <https://github.com/markdwashburn/rclone-mirror/issues>.
