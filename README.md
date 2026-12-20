# Coauthor for Mac

[Coauthor](https://coauthor.so) suggests the next few words as you type and helps you rewrite selected text. Suggestions and rewrites run on your Mac.

**Requires an Apple silicon Mac with macOS 14 Sonoma or later.**

## Install

[Download Coauthor.dmg](https://github.com/shobhit99/coauthor-releases/releases/latest/download/Coauthor.dmg) or install with Homebrew.

```sh
brew install --cask shobhit99/tap/coauthor
```

1. If you downloaded the disk image, open it and drag **Coauthor** into **Applications**.
2. Launch **Coauthor** from **Applications**. Follow the welcome screens to grant Accessibility and Input Monitoring access. Screen Recording is optional and provides context from your screen.
3. Choose a model. The recommended model downloads separately, so allow time for the download to finish.

After setup, open Coauthor from the menu bar to pause suggestions, change models, or exclude apps and websites.

## New in [Coauthor 0.1.3](releases/0.1.3.md)

### [Update channel](releases/0.1.3.md#update-channel)

In **Settings → About → Update channel**, choose **Stable** for the releases for everyone or **Beta** for early builds with the newest changes. Beta builds may have bugs. On Beta you still get every stable release.

## New in [Coauthor 0.1.2](releases/0.1.2.md)

### [Writing in 13 languages](releases/0.1.2.md#writing-in-13-languages)

In **Settings → General → Writing language**, choose **Automatic** to detect your language as you type or pick a preferred language. Coauthor adapts when you switch languages.

### Models and vocabulary

- **Use my own model file** in **Settings → Models** lets you select a compatible GGUF file without moving it.
- **iCloud Sync** is optional. To share learned words, turn it on in Settings on each Mac signed in to the same Apple Account. If you use **Select Folder…**, choose the same private iCloud Drive folder on each Mac. Coauthor stores vocabulary in readable files, so keep the folder private.

## Keyboard shortcuts

| Action | Default shortcut |
| --- | --- |
| Accept the next word | Tab |
| Accept the full suggestion | Backtick (&#96;) |
| Dismiss a suggestion | Esc |
| Rewrite selected text | Option + Backtick |

You can change shortcuts in **Settings → Keyboard**.

## Updates

Coauthor uses [Sparkle](https://sparkle-project.org/) to check for updates automatically. To check manually, open the Coauthor menu and choose **Check for Updates…**.

Beta builds appear in the release history as pre-releases. To get them through the app, choose **Beta** in **Settings → About → Update channel**. If you go back to **Stable**, the build you have stays until a newer stable release is out.

This repository hosts the [release history](https://github.com/shobhit99/coauthor-releases/releases), signed installers, and [update feed](https://raw.githubusercontent.com/shobhit99/coauthor-releases/main/appcast.xml).
