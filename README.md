# nova-os
# NOVA OS

A lightweight x86_64 Linux desktop OS built with Buildroot, designed for PCs with 4 GB of RAM.
It runs native Linux apps, Android apps (Waydroid), Windows apps (Wine), and has a local on-device AI assistant.

> Early development. Not production-ready. Test it in Live mode or QEMU before installing on a real disk.

## Download and install

1. Download `nova-os-x86_64.iso` from the **Releases** page. If it is split into `.000`, `.001` parts, join them on Windows with:
   `copy /b nova-os-x86_64.iso.* nova-os-x86_64.iso`
2. Write it to a USB stick (8 GB or more) with Rufus or balenaEtcher.
3. Boot from the stick in UEFI mode with Secure Boot turned off.
4. Pick **Install NOVA OS**, or **Try NOVA OS without installing**.

Installing erases the whole target disk. Full guide: [docs/INSTALL.ar.md](docs/INSTALL.ar.md).

## Features

- 4 GB RAM target: zram, tuned sysctl, earlyoom
- Native Linux apps with a Wayland desktop (NOVA Shell, Qt 6)
- Android apps through Waydroid (`nova-android`)
- Windows apps through Wine (`nova-windows`)
- Local AI assistant with llama.cpp and OCR (`nova-ai`)
- Hardened kernel, default-deny firewall, optional LUKS2 disk encryption

## Known limits

- Secure Boot is not supported yet.
- The installer is text-based, and it uses the whole disk (no dual boot).
- Windows and Android compatibility depends on hardware and drivers.

## Build

Builds run on GitHub: Actions, then **Build NOVA OS image**, then Run workflow. Details: docs/GITHUB-BUILD.md.
