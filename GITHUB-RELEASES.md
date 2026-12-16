# ViraOS releases — archive notes

Repository: https://github.com/vira10labs/viraos

> **Read this first:** ViraOS is experimental. Back up anything important before testing. Boot from USB and choose **Keep on USB** unless you fully understand the install choices. **Erase really erases the whole drive.** Old builds below are kept for history/testing only and are marked **UNRECOMMENDED**. Do not use an old build as your main system.
>
> Minimum listed RAM: **8 GB**. x86_64 only. Older builds require Secure Boot **off** (unsigned bootloader); changing Secure Boot on a BitLocker Windows machine can trigger a BitLocker recovery-key prompt when returning to Windows, so have the recovery key ready first.

## Current live test build

### ViraOS test build — 2026-12-16 (live, not a public release)

- **Status:** current test build for Tomas + Elias; **not a finished public release**
- **Files:** `ViraOS.iso`, `ViraOS-final.iso`, `ViraOS-testbuild-dec16.iso` (identical copies)
- **Size:** 1,040,672,768 bytes
- **SHA-256:** `d6d17ff50f4aff315224532fee8cbb85bb30c629c49ffaec3ce96f982ad7e9c6`
- **Download:** https://drive.usercontent.google.com/download?id=1o1kdCV_fzR6zWVK0viYgHuuMzdJzjGmg&export=download&confirm=t
- **What improved:** Safari (real Firefox underneath, Bing default) opens as an inset ViraOS window instead of badly embedded/default-Linux-looking; Mozilla apt repository key fixed; Finder `.deb` installer added (Steam install later proved working on real hardware).
- **Known errors / limits:**
  - Storage may report about **1 GB free** even when much more is free.
  - Settings > Software Update may show a **404 manifest error** (update hosting was not live in this build).
  - Exact-ISO verification only reached Setup Assistant through the storage choice in QEMU before the VM died in a runtime restart; desktop/Safari on this exact checksum was not click-verified in QEMU.
  - HP/hardware verdicts were still pending for Iris Xe Safari embedding, Wi-Fi connect, Bluetooth pairing, battery, lid sleep/lock, brightness, Night Shift, camera/mic at ship time.
  - Installed apps did not yet reliably get their real icon + proper Launchpad opening; App Store catalog/icon sizing was still being improved.
  - Secure Boot must be off; Fortnite/Epic Linux-beta conformance is not in this build.

---

## Old builds — UNRECOMMENDED

Publish these only as clearly labelled prerelease/archive entries, if at all. Suggested GitHub setting for every entry in this section: **pre-release**, title prefixed with **UNRECOMMENDED**.

### UNRECOMMENDED — overnight build before Safari-embedding fix — 2026-12-16

- **File:** `ViraOS-overnight-pre-safari-fix.iso`
- **Size:** 1,040,658,432 bytes
- **SHA-256:** `c092f2c9b3f85d95d59592e6becbe72a53d0580bd20364b773970522abc9c352`
- **Download:** https://drive.usercontent.google.com/download?id=1Lus4OxmtCMh8yN3xVntP2Gd3AjVRteP5&export=download&confirm=t
- **Known errors:**
  - On Tomas's HP, Safari opened badly embedded like a completely different default-Linux window (closing it returned to ViraOS).
  - Elias hit the unsigned Mozilla apt repository GPG/apt-key error; `apt install` (Steam attempt) failed.
  - `.deb` files could not be run/installed properly.
  - Software Update returned 404 manifest errors.
  - Storage could say 1 GB left despite 20 GB free, in persistent and non-persistent boot options.
  - Wi-Fi/Bluetooth/battery/lid/brightness/Night Shift/camera/mic were implemented or endpoint-checked but HP-untested at ship time.

### UNRECOMMENDED — Safari embedding fix attempts (superseded) — 2026-12-16

These were intermediate attempts while fixing Safari window embedding. They were superseded the same day; do not download them instead of the live test build.

#### `ViraOS-safari-fix.iso`

- **Size:** 1,040,658,432 bytes
- **SHA-256:** `bd8348af0387c419f0d962a82fcddaf44e7ae53a2339de6131f9c59cf340620c`
- **Download:** not published
- **Known errors:** superseded embedding attempt; carries the same frozen storage-reporting and Software Update 404 issues as the overnight build; not the verified final embedding fix.

#### `ViraOS-safari-fix2-superseded.iso`

- **Size:** 1,040,658,432 bytes
- **SHA-256:** `a95d5371b9dd8e8c82cb3f1b60a744eb4145c2a8241105787c2162f7bca9ba32`
- **Download:** not published
- **Known errors:** superseded embedding attempt; same frozen storage/Software Update issues; replaced before release.

#### `ViraOS-safari-embed1-superseded.iso` / `ViraOS-embed-verified-superseded.iso`

- **Size:** 1,040,658,432 bytes each (identical copies)
- **SHA-256:** `113ca516c49c9984a2fe4d439f33cee0777597dc91389f123c315810ffd71bc3`
- **Download:** not published
- **Known errors:** embedding verified on the carried build in QEMU, but superseded by the live test build with apt-key and `.deb` installer fixes; same frozen storage/Software Update issues.

### UNRECOMMENDED — broken boot-hang build — 2026-12-15/16

- **File:** `ViraOS-prev-056ebc.iso`
- **Size:** 875,198,464 bytes
- **SHA-256:** `056ebc4a7d5008def0642208400d3a096560c5478cd4b91065f74d68adbf112c`
- **Download:** **do not publish / do not download**
- **Known errors:** shipped unverified; boot-hung to a black screen with cursor (`/init` could not open `/tmp/custom_mounts.list`). This is the broken 875 MB build. Kept only as a local artifact for diagnosis.

### UNRECOMMENDED — pre-final test intermediate — 2026-12-15

- **File:** `ViraOS-prev-test.iso`
- **Size:** 865,265,664 bytes
- **SHA-256:** `bcfa6362d9afa42e279babc0a75cd44ca3b33688b1371a02040fc653f3219f0a`
- **Download:** not published
- **Known errors:** intermediate test build from before the overnight fix round. Expect the Dec 15 HP fault list: Firefox fullscreen hijack/cursor change, Wi-Fi unauthorized + wrong administrator-password field, no Bluetooth nearby pairing, fake/always-on-power battery, function keys not working, hit boxes/tooltips, fake storage, Finder dot disappearing, Night Shift not working, fake audio names/volume mismatch, About crashing to a Chromium “Aw Snap” page, lid/cursor-edge issues. Superseded.

### UNRECOMMENDED — pre-contrast build — 2026-12-15

- **File:** `ViraOS-pre-contrast.iso`
- **Size:** 756,387,840 bytes
- **SHA-256:** `f47ca51dcd495cddfb82b69ac50606d3a1c8fe6f92474c3c74fd58a0b249993a`
- **Download:** https://drive.usercontent.google.com/download?id=1d7T9-IC29uggE-9r7mgokND1n4AM0Ds0&export=download&confirm=t
- **Known errors:**
  - Light/dark contrast poorly adapted (for example Finder dark text on dark backgrounds).
  - Chromium clipboard-permission popup could leak over the desktop.
  - Browser was not yet the demanded real latest Firefox experience; modern sites could refuse/fail.
  - Erase install was not yet hardened enough: Elias accidentally chose erase on his real old laptop and Windows/files were wiped. **Never pick erase on a machine you care about.**
  - Accent colours, About hardware, apt Terminal, Software Update system and hardened erase were still being added after this build.

### UNRECOMMENDED — drivers/appearance build, shipped unverified — 2026-12-15

- **File:** `ViraOS-pre-storage-fixes.iso`
- **Size:** 721,168,384 bytes
- **SHA-256:** `6cd319db118e526df3e2b8d82f3f888294789eb38fe0ddee126a6466eff60f4c`
- **Download:** https://drive.usercontent.google.com/download?id=1Kg2SP231GhhDZWAZ5Ed75E48g_dj7IZI&export=download&confirm=t
- **Known errors:**
  - Shipped without final verification at Tomas's instruction.
  - Finder right-click/create could escape into GNOME Files instead of staying inside Finder.
  - Persistence did not reliably survive restart on an Etcher-written stick without a persistence partition.
  - Storage settings could show fake/browser-quota numbers instead of real boot-mode storage.
  - Volume could intermittently do nothing.
  - Browser links/modern-site loading, Chromium status-bar/cursor leaks, Safari icon size and dark/light adaptation were still being fixed around this era.
  - Installer/storage/update safety work was not yet complete.

### UNRECOMMENDED — click-fixed known-good backup — 2026-12-14/15

- **File:** `ViraOS-clickfixed-known-good.iso`
- **Size:** 469,782,528 bytes
- **SHA-256:** `5669c786a3dfe8dee1c4e656c3d418c30eca512b40b5bf4fb1da9490f72f2231`
- **Download:** https://drive.usercontent.google.com/download?id=1PMxwjh0WoNHlwKAUMmmrm4JHletSSdUP&export=download&confirm=t
- **Why it exists:** first build where the dead-click bug was root-caused (openbox frame mousebinds swallowing presses) and verified by full mouse click-through in QEMU.
- **Known errors / missing later work:** no full Wi-Fi/Bluetooth firmware bundle yet (Wi-Fi drivers missing on Tomas's HP), no later installer/persistence/storage/update system, no real-Firefox Safari window, no overnight hardware fixes. Historical fallback only.

---

## In-development builds — do not publish yet

These files existed locally while the next version was being built. They are **not** old public versions and should not be published until Tomas says that version is finished and verified.

### NOT RELEASED — `ViraOS-nextversion.iso`

- **Size:** 942,548,992 bytes
- **SHA-256:** `b643d52129441fa6be0d4d9fbca4bcf910c3b557852d5059616152382cb7cdaa`
- **Download:** not published
- **Status:** next-version work in progress (update hosting/channels, storage fix, lid sleep/lock, Fortnite/Secure Boot investigation). Hardware verdicts pending; BitLocker zero-prompt behaviour is not guaranteed.

### NOT RELEASED — `ViraOS-nextversion-final.iso`

- **Size:** 1,083,377,664 bytes
- **SHA-256:** `0f4c84d1dc21d37a4470a8ab67ec0c31609093ab4bd6a8bb0ccc6aff450e1517`
- **Download:** not published
- **Status:** local next-version candidate only. Do not publish until the finished ISO is verified and Tomas approves release; installed-app icons/Launchpad, App Store catalog/icon sizing, lid behaviour and update publishing still need final proof.

---

## Publishing checklist (for Tomas / maintainer)

1. Create each GitHub release as **pre-release** unless it is the finished public version.
2. Prefix every old-build title with **UNRECOMMENDED**.
3. Paste the matching section above as the release description, including size + SHA-256.
4. Attach the ISO only if you actually want that old build downloadable; the broken boot-hang build should not be attached.
5. Never publish debug logins/passwords, private keys, or source archives with secrets in release notes or assets.
6. Broken updates stay unpublished: test channel first, publish to stable only after verification.
