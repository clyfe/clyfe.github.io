---
title:  "Gnome extensions I use"
description: These extensions make the experience mostly Unity like
date:   2026-12-31 10:00:00 +0200
categories: gnome
tags: gnome
---
I use a number of Gnome extensions, to make my desktop experience a bit more pallatable, on top of those that come already with Ubuntu, my operating system. The bash based installation is inspired from [this](https://github.com/omacom/omakub/blob/master/install/desktop/set-gnome-extensions.sh) Omakub install script. We start by installing the extension manager GUI and the CLI:

```bash
sudo apt install -y gnome-shell-extension-manager
pipx install gnome-extensions-cli --system-site-packages
```

## Caffeine

[Caffeine](https://extensions.gnome.org/extension/517/caffeine/) disables the screensaver and auto suspend with a quick setting toggle.

```bash
gext install caffeine@patapon.info
```

## Fildem

[Fildem](https://github.com/gonzaarcr/Fildem/) implements a global top menu bar with HUD menu like in Unity. It's unmaintained so I have to do a lot of tweaks to get it working, starting from [this](https://github.com/gonzaarcr/Fildem/pull/176) branch, but that's for another post. For now you may want to skip it.

## Hide minimized

[Hide minimized](https://extensions.gnome.org/extension/2639/hide-minimized/) is a gnome shell extension to hide minimized windows in overview.

```bash
gext install hide-minimized@danigm.net
```

## Unite

My main use case for [unite shell](https://github.com/hardpixel/unite-shell) is getting a bit more screen real estate on my small laptop screen, in maximised windows. Otherwise, it emulates the [unity](https://en.wikipedia.org/wiki/Unity_%28user_interface%29) graphical shell to some extent. Allthough maintained it's [no longer published](https://github.com/hardpixel/unite-shell/issues/353) to the extensions store, so we have to install from github releases.

```bash
sudo apt install x11-utils
wget https://github.com/hardpixel/unite-shell/releases/download/v86/unite-v86.zip
gnome-extensions install --force unite-v86.zip
```

## Vitals

[Vitals](https://extensions.gnome.org/extension/1460/vitals/) is a one stop shop to monitor all of your vital sensors like cpu, memory etc. in the system status area.

```bash
gext install Vitals@CoreCoding.com
```

## Workspace matrix

[Workspace matrix](https://extensions.gnome.org/extension/1485/workspace-matrix/) arranges workspaces in a two dimensional grid with workspace thumbnails, which I find more ergonomic for my taste. I use the classical `2x2=4` screens.

```bash
gext install wsmatrix@martin.zurowietz.de
```

What extensions do you use?
