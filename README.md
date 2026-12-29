# ProtoRail — Official Releases

**ProtoRail** is a native, high-performance desktop electronic design automation (EDA) and circuit simulation workbench built in Rust. It combines schematic capture, real-time MNA circuit simulation, custom component authoring (PRSL), and 3D procedural modeling in a single portable application.

> **Repository Notice:** This repository hosts official compiled binary releases, cryptographically signed update manifests, and the public issue tracker for ProtoRail. Source code is maintained privately.

---

## Download & Installation

1. Open the **[Releases](https://github.com/mikeedudee/ProtoRail-Releases/releases/latest)** page and download the latest `ProtoRail-vX.Y.Z-win64.zip` archive.
2. Extract the archive to any writable folder (e.g., `C:\Tools\ProtoRail\`).
3. Launch **`ProtoRail.exe`**. All user projects, custom libraries, themes, and logs stay cleanly organized inside the companion `ProtoRail_Data\` directory.

### System Requirements
* **OS:** Windows 10 or Windows 11 (64-bit / x86_64)
* **Graphics:** OpenGL 3.2+ compatible GPU
* **Storage:** ~50 MB free disk space

### Security & Integrity Verification
Every official release includes a `SHA256SUMS.txt` manifest and an offline-signed `SHA256SUMS.txt.sig` Ed25519 signature. ProtoRail's built-in updater verifies both the Ed25519 signature and the SHA-256 digest automatically before staging or applying any update.

---

## Reporting Bugs & Feedback

* **In-App (Recommended):** Use **Help → Report Bug / Feedback...** inside ProtoRail, or click **Report on GitHub...** in the Crash Reporter. Both options automatically attach sanitized environment diagnostics (`ProtoRail version`, `OS`, `architecture`) without exposing local usernames or private file paths.
* **Web:** Open a new ticket in the **[Issues](https://github.com/mikeedudee/ProtoRail-Releases/issues)** tab with your ProtoRail version, steps to reproduce, and any relevant screenshots or log excerpts.

---

## License & Copyright

Copyright © 2026 **ProtoRail Lab / Hiraya Engineering Industries Inc.** All Rights Reserved.  
Compiled binaries distributed through this repository are proprietary software. Redistribution, reverse engineering, or unauthorized modification is prohibited without explicit written permission.
