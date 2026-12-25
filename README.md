# Magisk-Desktop v31.1 — Kotlin Android Boot & Module Companion

**Magisk-Desktop** (`v31.1`) streamlines desktop workflows around Android `boot.img` / `init_boot.img` inspection, AVB footer checks, A/B OTA slot tracking, and module ZIP manifest validation.
<img width="1920" height="1080" alt="images1" src="https://github.com/user-attachments/assets/d1db66e1-4575-496c-a995-105af2bdf480" />

## Boot Image Inspection, AVB Metadata and Module Manifests

Prepare and review Android artifacts on desktop before running `fastboot` commands over USB.

- **A/B Slot Clarity**: Displays active slot metadata (`_a` / `_b`), ramdisk compression format, and page size.
- **Module Catalog Checker**: Validates `module.prop` fields (`id`, `name`, `version`, `versionCode`, `author`) cleanly.
- **Zygisk & Allowlist Notes**: Organizes per-package configuration profiles across Magisk v31.1 and KernelSU environments.

<img width="745" height="412" alt="images2" src="https://github.com/user-attachments/assets/44c32ac0-125e-4aac-8b27-9c50db44e513" />
<img width="1200" height="800" alt="images3" src="https://github.com/user-attachments/assets/a3dedc16-1153-4802-953f-af9bcf1927b6" />

## Kotlin CLI Manifest Inspector

Run the bundled Kotlin utility (`files/src/main/kotlin/`) to verify `module.prop` entries and print structured boot image summary profiles.

<img width="1920" height="1080" alt="images4" src="https://github.com/user-attachments/assets/487f87f4-2e77-46ad-a6cd-739ae3c74121" />

### Build & Run

```bash
kotlinc src/main/kotlin/dev/magiskdesk/Main.kt -include-runtime -d magisk-desk.jar
java -jar magisk-desk.jar --slot a --compression lz4
```
<img width="1920" height="1080" alt="images5" src="https://github.com/user-attachments/assets/42cb3b83-dc5c-479e-b6a1-7919d2e45f0b" />
