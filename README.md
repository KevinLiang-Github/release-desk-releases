<!--
  The README for the PUBLIC releases repo. It is not published by scripts/release.ps1: copy it to the
  repo by hand as README.md, replacing OWNER/RELEASES_REPO with the real owner and repo (the same
  ones as in src-tauri/tauri.conf.json and src/app/core/update/releases-url.ts).
-->
# Release Desk

Release Desk is a Windows desktop app that prepares a team's UAT and Production releases: it finds the tickets and pull requests that belong in a release, fills in the release form and the approval email and logs the time.
It installs per user with no administrator rights, and it updates itself from the releases in this repo.

**Download:** [the latest release](https://github.com/OWNER/RELEASES_REPO/releases/latest) - run `ReleaseDesk_<version>_x64-setup.exe`.

Every release is signed. The app only installs an update signed with the team's private signing key, and if that key or its password is lost, no installed copy can update itself again and everyone must reinstall by hand.
