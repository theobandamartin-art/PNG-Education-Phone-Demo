# PNG National Education Portal — Phone Demo

This branch adds a phone-friendly, installable web-app prototype in the `mobile/` folder. It is designed to work in modern Android and iPhone browsers.

## Preview locally
Open `mobile/index.html` in a browser for a basic preview. For install and offline caching, serve the folder over HTTPS (or localhost); service workers do not run from a normal file:// link.

## Demo sign-in
All demo accounts use password `Demo123!`:
- student
- parent
- teacher
- school
- officer
- national

## Install on a phone
Once the folder is hosted on an HTTPS website:
- Android: open the website in Chrome and choose Install app / Add to Home screen.
- iPhone: open in Safari, tap Share, then Add to Home Screen.

## Limitations — important
This is a visual/navigation prototype only. It uses fictional demonstration labels and a hard-coded sample login in browser code. It has no real authentication, server, database, account provisioning, parent-child verification, live student records, secure sync, or working Bud-E AI. Do not use real student information or treat this demo as secure. Offline caching only keeps the app shell available; it does not synchronise records. A production portal needs a secure backend, HTTPS hosting, proper identity and access controls, encrypted data handling, audit logs, backups, and security testing.
