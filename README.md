# Raccoon OS

A custom Linux distribution built from source using Linux From Scratch (LFS) 12.4, running an Xfce desktop environment.

## Overview
- Base: LFS 12.4, SysVinit, x86_64
- Desktop: Xfce4
- Tested in: VirtualBox

## Features
- Full Xfce desktop (window manager, panel, file manager)
- Thunar file manager
- xterm terminal
- Custom raccoon branding

## Download
The full pre-built VM image (OVA) is available here: ADD_LINK_HERE

Import it into VirtualBox via File > Import Appliance.

## Building from scratch
This OS follows the standard LFS 12.4 build process, with Xfce4 and supporting libraries built on top.

## Known limitations
- Networking must be configured manually each boot
- No package manager, packages are built from source manually
- Compositing is disabled in Xfwm4 due to missing libGL by default
