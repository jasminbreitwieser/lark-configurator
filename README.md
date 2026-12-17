# Lark study configurator (GitHub Pages site 2)

A web page that guides researchers through setting up a Lark study. At the end they download
one file (e.g. `PILOT1.json`) and send it to the Lark team, who publish it on site 1.

The page runs entirely in the researcher's browser: nothing is uploaded or stored on a server.
Only the study code is looked up on site 1, to warn when it is already in use.
Work in progress is kept in the browser (local storage) until they start over. It checks the
configuration with Lark's own rules and shows a live preview of the questions as they appear in
Lark.

## Setup (about 5 minutes, in the browser)

1. On github.com: **New repository** → e.g. `lark-configurator` → **Public** → **Create repository**.
2. **uploading an existing file** → drag in everything from this folder (`index.html`, the
   folder `assets`, `README.md`) → **Commit changes**.
3. **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`,
   folder `/ (root)` → **Save**.
4. After about a minute the configurator is at `https://<account>.github.io/<repository>/`.
   Send this link to researchers.

## Updating

When Lark's rules change (a new Lark version), rebuild in the Lark project with
`npm run build:pages` and upload the new files over the old ones. Delete the old files in
`assets` that are no longer in the new build, or start with an empty repository.
