---
title: "Homebrew support with brew-proxy"
date: 2026-12-01
---

![brew-proxy](../../../assets/brew-proxy.png)

When we [launched our own package repo](/blog/our-own-package-repo/), we mentioned
that it may open up possibilities like including brew-proxy. Thanks to the
community, that happened faster than expected :P

AstrOS now ships [brew-proxy](https://codeberg.org/HastD/brew-proxy) in the base
image, making [Homebrew](https://brew.sh/) a much safer option for terminal tools
you can't get as a Flatpak or don't want in a Distrobox.

Normally, brew on Linux is owned by your own user, so any program
you run could modify your installation. With brew-proxy, `/home/linuxbrew` is
owned by a dedicated `linuxbrew` user instead. Your `brew` commands are forwarded
to a small service running as that user, and commands like installing or
removing packages ask for your password through Polkit first.

AstrOS also keeps system binaries ahead of Homebrew in your `PATH`, so a package
from brew can't override system packages like dbus.

Setup instructions are in our [documentation](/astros/installing-software/#brew).

Thanks a lot to [d0s1s](https://code.astros-linux.org/d0s1s) for
[packaging brew-proxy](https://code.astros-linux.org/AstrOS/repo/pulls/1) and
[adding it to AstrOS](https://code.astros-linux.org/AstrOS/AstrOS/pulls/72),
to HastD for creating brew-proxy, and to Universal Blue for the
[PATH setup](https://github.com/ublue-os/brew/blob/main/system_files/etc/profile.d/brew.sh)
we borrowed!
