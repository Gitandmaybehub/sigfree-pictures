# sigfree-pictures

Public image host for email signatures created with [SigFree](https://github.com/Gitandmaybehub/sigfree).

## How it works

- Files in `uploads/` are photos, logos, and social icons loaded by email clients (such as Gmail, Apple Mail, Outlook, and iCloud Mail) when displaying sent emails.
- Each file is named by the SHA-256 hash of its contents (`.png`, `.jpg`, or `.gif`), so uploading a new picture does not overwrite or break images already used in sent signatures.

## Privacy

This repository is public so email apps can load signature images without signing in. Do not upload private photos or files that should not be publicly accessible.
