# MacLin

**MacLin** is a lightweight, native macOS application built in Swift and SwiftUI that runs full Linux desktop environments using Apple’s native `Virtualization.framework`—no third-party hypervisors required.

> **Status: Early Release (`v0.1`)**  
> Built against Apple's `Virtualization.framework` APIs. Testers with physical Intel and Apple Silicon Macs are welcome to try it out and open issues or pull requests!

---

## Features
* **Native Performance:** Powered directly by macOS `Virtualization.framework` (`VZEFIBootLoader` + `VZVirtioGraphics`).
* **Universal Mac Support:** Compiles natively for both **Apple Silicon (M1–M4)** and **Intel (`x86_64`)** Macs.
* **Distro-Agnostic:** Boot any standard UEFI Linux `.iso` (Ubuntu, Kubuntu, Fedora, Debian, Arch, Linux Mint, etc.).
* **Sparse Virtual Storage:** Automatically creates a 25 GB sparse disk image (`linux_disk.img`) and persistent UEFI NVRAM (`efi_vars.fd`) in `~/Library/Application Support/MacLin` that only uses disk space as you install files.
* **Dynamic Display Scaling:** Resizing the MacLin window automatically adjusts the Linux desktop resolution (macOS 14+).
* **Live Media Toggle:** Easily attach or eject the installer `.iso` after finishing OS installation.

---

## System Requirements
* **OS:** macOS 13.0 (Ventura) or newer
* **Hardware:** Any physical Apple Silicon Mac or Intel Mac with VT-x/EPT support *(nested virtualization inside VMs is generally not supported by macOS)*
* **Linux ISO Architecture:** Must match your host Mac's CPU:
  * **Apple Silicon Macs:** Use `ARM64` (`aarch64`) Linux ISOs (e.g., Ubuntu ARM64, Fedora ARM64, Debian ARM64).
  * **Intel Macs:** Use `x86_64` (`amd64`) Linux ISOs (e.g., Kubuntu, Arch Linux, Linux Mint, Ubuntu Desktop).

---

## Installation (Pre-Built `.app`)
1. Download **`MacLin.zip`** from the [Releases](https://github.com) page.
2. Double-click `MacLin.zip` to extract **`MacLin.app`** and move it to your **Applications** folder.
3. Because this early release is ad-hoc signed without an Apple Developer notarization certificate, **right-click `MacLin.app` > Open** on first launch (or run `xattr -cr /Applications/MacLin.app` in Terminal).

---

## Quick Start Guide
1. Open **MacLin** and click **Choose ISO...** to select your Linux `.iso` file.
2. Adjust your desired **CPU cores** and **RAM**, and make sure **Attach ISO** is toggled **On**.
3. Click **Boot Linux** and install the distro onto the 25 GB virtual hard drive inside the window.
4. Once installation finishes, shut down Linux, toggle **Attach ISO** **Off**, and click **Boot Linux** again to boot directly into your installed desktop.

---

## Building from Source
1. Clone this repository:
   ```bash
   git clone https://github.com
   ```
2. Open `MacLin.xcodeproj` in **Xcode 15+**.
3. Select the **MacLin** target > **Signing & Capabilities** and set signing to **Sign to Run Locally** (or your personal Apple ID).
4. Ensure `MacLin.entitlements` includes `com.apple.security.virtualization = true`.
5. Press **Cmd + R** to build and run.

---

## License
MIT License — Copyright (c) 2026 AidenMigGamer
