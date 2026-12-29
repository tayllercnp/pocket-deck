<h1 align="center">pocket-deck</h1>
<p align="center">
  <img src="https://img.shields.io/github/stars/tayllercnp/pocket-deck?style=social" alt="GitHub stars">
  <img src="https://img.shields.io/github/last-commit/tayllercnp/pocket-deck" alt="Last commit">
  <img src="https://img.shields.io/github/issues/tayllercnp/pocket-deck" alt="Open issues">
  <img src="https://img.shields.io/github/languages/top/tayllercnp/pocket-deck" alt="Top language: Kotlin">
</p>
<p align="center">Windows applications and games on Android, powered by Wine and Box64/86 translation.</p>

---

## Introduction

pocket-deck is a mirror of **Bannerlator**, an Android app that runs Windows PC games and applications using Wine and Box64/86. Bannerlator is a personal, community-driven continuation of the discontinued Winlator Star Bionic project. This repository keeps the upstream code, build pipeline, and release workflow, with its history re-authored to this owner.

Upstream describes Bannerlator as a personal build made for its author's own devices. It is published as-is, and this mirror carries the same stance. Read the [Provenance and credits](#provenance-and-credits) section before relying on it.

## Table of Contents

- [Introduction](#introduction)
- [What it does](#what-it-does)
- [Features](#features)
- [Quick start / Installation](#quick-start--installation)
- [Usage](#usage)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## What it does

Bannerlator lets you run Windows applications and games on an Android device. It layers:

1. **Wine**, which provides the Windows API layer.
2. **Box64/86** (with FEX core assets bundled), which translates x86 and x86-64 instructions for the Android device's ARM64 CPU.
3. **Graphics translation layers** such as DXVK and VKD3D, which map Direct3D calls to Vulkan.

The Android app is written in Kotlin and Compose and provides the shell around this runtime.

## Features

- Wine-based Windows runtime with bundled Box64 and FEX core packages (`app/src/main/assets/box64/`, `app/src/main/assets/fexcore/`).
- Direct3D-to-Vulkan translation through bundled DXVK, DXWrapper, and VKD3D packages (`app/src/main/assets/dxwrapper/`).
- DirectDraw wrappers, including cnc-ddraw, d7vk, dd7to9, dgvoodoo, and nglide (`app/src/main/assets/ddrawrapper/`).
- Windows component packages for DirectX, DirectSound, DirectShow, XAudio, and Visual C++ runtimes (`app/src/main/assets/wincomponents/`).
- Input controls with bundled icons and profiles (`app/src/main/assets/inputcontrols/`).
- Graphics driver packages and wrappers, including Turnip and Zink DLLs (`app/src/main/assets/graphics_driver/`).
- Audio support through PulseAudio and DirectAudio builds for several Wine versions (`app/src/main/assets/pulseaudio.tzst`, `app/src/main/assets/directaudio/`).
- Steam-related assets and a native Steam build workflow (`app/src/main/assets/steamclient/`, `.github/workflows/build-steamlite-agent.yml`).
- Per-variant app labels and package names (see [Usage](#usage)).
- Automated builds, releases, release-note checks, and VirusTotal scanning through GitHub Actions.
- Android 8.0 (API 26) and newer.
- Optional root-
