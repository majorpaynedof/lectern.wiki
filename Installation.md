# Installation

## Install

1. Go to the [Releases page](https://github.com/majorpaynedof/lectern/releases) and download the newest `Lectern-Setup-<version>.exe`.
2. Run it. Lectern installs for your Windows user only, so no administrator prompt appears.
3. Choose whether you want a desktop shortcut, then finish. Lectern can start straight away.

Lectern installs to `%LOCALAPPDATA%\Programs\Lectern`. Everything it needs comes with it, including the Visual C++ runtime, so there's nothing else to install.

### "Windows protected your PC"

Releases aren't code-signed yet, so Windows SmartScreen may warn about an unrecognised app. Click **More info → Run anyway**.

If **Smart App Control** is turned on (Windows Security → App & browser control), Windows blocks unsigned apps completely and offers no "Run anyway". Signing releases is planned. Until then, Lectern can't run on PCs with Smart App Control turned on.

## Update

Download and run the newer installer. It upgrades Lectern in place and keeps your sign-in, settings and downloads. You can check which version you have under **Appearance → About**.

## Uninstall

Go to **Settings → Apps → Installed apps → Lectern → Uninstall**.

Uninstalling leaves your settings and downloaded books in `%APPDATA%\Lectern`. Delete that folder too if you want to remove everything.
