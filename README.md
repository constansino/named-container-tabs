# Named Container Tabs

Show container names directly on tabs in Zen Browser.

![Named Container Tabs real effect](https://0x0.st/PaCl.png)

## What this mod does

- Keeps selected-tab container color highlight.
- Adds a compact badge above the tab title with your container label.
- Shows only the label text (no `Container` prefix).

## Use it now (no waiting for store review)

Use `chrome.manual.css` if you want others to install immediately:

1. Open your Zen profile folder.
2. Go to `chrome/` (create it if missing).
3. Copy `chrome.manual.css` content into `userChrome.css`.
4. Make sure `toolkit.legacyUserProfileCustomizations.stylesheets=true`.
5. Restart Zen.

## Store version

For Zen theme-store submission, use:

- `chrome.css`
- `preferences.json`
- `readme.md`
- `image.png` (600x400 PNG)

The store version uses mod preferences like `mod.named_container_tabs.name_6`.

## Map label to real container IDs

Container IDs are not always `1,2,3...`. Check your mapping from `containers.json`.

PowerShell example:

```powershell
$profile = "C:\Users\1\AppData\Roaming\zen\Profiles\ni14vvnl.Default (release)"
(Get-Content "$profile\containers.json" -Raw | ConvertFrom-Json).identities |
  Where-Object { $_.public } |
  Select-Object name, userContextId
```

Then map:

- if name `01` has `userContextId=6`, set `name_6 = 01`
- if name `07` has `userContextId=12`, set `name_12 = 07`

## Repository homepage for submission

Yes, you should put your repo URL in the `Homepage` field when submitting:

- `https://github.com/<your-user>/<your-repo>`

This helps review, version tracking, and issue reporting.
