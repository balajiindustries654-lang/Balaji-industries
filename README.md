# Balaji Pro - web

The web version of Balaji Pro lives in `pro/` (compiled files only, no source code):
https://balajiindustries654-lang.github.io/Balaji-industries/pro/

The address of the repository itself opens it too. The old Balaji Industries web page and its two Android build
workflows are switched off (the workflows are kept in `.github/_off/`; the old page is in the git history).

## version.json (force update, from Balaji Pro build 230)

`version.json` in the root of this repository tells the apps which builds may still be used:

- `min_build` - an app BELOW this build only sees the "A new update is here" screen (0 = nobody is blocked).
- `latest_build` - an app below it (but not below `min_build`) sees a small closable bar with "Update".
- `android_url` / `windows_url` / `web_url` - where the Update button goes (empty: Android = the Play Store page).

Set `min_build` only AFTER the new build is live on Google Play and the new Windows setup is ready. Builds older than 230 do not read this file.
