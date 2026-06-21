# GitLab Colorblind Mode

A small browser extension that gives GitLab a colorblind-friendly palette, like GitHub's "Protanopia & deuteranopia" theme. Green becomes blue and red becomes orange for pipeline statuses, badges, alerts and buttons.

Code diffs keep GitLab's normal red/green colors.

| Before | After |
| --- | --- |
| ![Before](screenshots/before.png) | ![After](screenshots/after.png) |

## Install

### Firefox

1. Open `about:debugging#/runtime/this-firefox`.
2. Click **Load Temporary Add-on...** and pick `manifest.json`.

Temporary add-ons are removed when Firefox restarts. To keep it installed, sign it as an unlisted add-on:

```bash
npx web-ext sign --channel=unlisted --api-key=YOUR_KEY --api-secret=YOUR_SECRET
```

If GitLab doesn't change color, allow the add-on on your GitLab site under `about:addons` > GitLab Colorblind Mode > **Permissions**.

### Chrome, Edge, Brave

1. Open `chrome://extensions`.
2. Turn on **Developer mode**.
3. Click **Load unpacked** and pick this folder.

## Self-hosted GitLab

Add your GitLab address to `content_scripts.matches` in `manifest.json` and reload the extension.
