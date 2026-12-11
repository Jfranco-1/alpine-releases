<div align="center">

<picture>
  <img src="assets/alpine-banner.svg" alt="Alpine — Android Test Releases" width="100%" />
</picture>

<br />

<p>
  <a href="https://github.com/AlpineBuilds/alpine-releases/releases">
    <img src="https://img.shields.io/github/v/release/AlpineBuilds/alpine-releases?include_prereleases&style=for-the-badge&label=Latest%20Build&color=3FC7A8&labelColor=0E2540" alt="Latest Build" />
  </a>
  <a href="https://github.com/AlpineBuilds/alpine-releases/releases">
    <img src="https://img.shields.io/github/downloads/AlpineBuilds/alpine-releases/total?style=for-the-badge&label=Downloads&color=6F94B6&labelColor=0E2540" alt="Total Downloads" />
  </a>
  <a href="https://ko-fi.com/alpineonandroid">
    <img src="https://img.shields.io/badge/Support%20on-Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white&labelColor=0E2540" alt="Support Alpine on Ko-fi" />
  </a>
</p>

<p>
  <strong>Alpine</strong> is a performance-tuned Android Vulkan runtime and Turnip GPU driver build,<br />
  profiled and optimized for the <strong>AYN Thor Max</strong> (Snapdragon 8 Gen 2 · Adreno 740).
</p>

<p>
  <a href="https://github.com/AlpineBuilds/alpine-releases/releases"><strong>Download Latest Release</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://ko-fi.com/alpineonandroid"><strong>Support Development on Ko-fi</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="#quick-start"><strong>Install Guide</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="#reporting-issues--logs"><strong>Send Logs</strong></a>
</p>

</div>

---

> [!TIP]
> **Support development:** Optional tips help support ongoing Android Vulkan graphics, GPU driver, and handheld performance work on **[Ko-fi (ko-fi.com/alpineonandroid)](https://ko-fi.com/alpineonandroid)**. Donations are completely optional and unlock nothing—every build stays free.

> [!CAUTION]
> **Never uninstall Alpine to install a newer build.** Uninstalling deletes your saves and prepared game pack. Every release here is signed with the same key and installs directly over the previous build. If Android refuses an update, share the error message instead of uninstalling.

---

## Quick Start

| Step | Action |
| :--- | :--- |
| **1. Download** | Grab the latest APK from [**Releases**](https://github.com/AlpineBuilds/alpine-releases/releases) (or the tester bundle `.zip`, which also includes the standalone Turnip driver and full tester guide). |
| **2. Install** | Install the APK directly over your existing Alpine app. On first launch, Alpine installs its bundled Turnip driver and selects it automatically. |
| **3. Prepare** | Add your own legally backed-up files and tap **Prepare** to build the local pack and shader cache. Keep the device charging during first-time setup. |
| **4. Play** | Close background apps and tap **Play**. The first visit to an area compiles pipelines and may hitch briefly—judge frame pacing from the second run. |

---

## Automatic Updates

Alpine checks this repository every time it opens:

- When a newer release is available, the app shows the changelog with a one-tap **Update** button.
- You can also check manually at any time under **Settings › Updates › Check for updates**.
- Updates install in place so your saves and prepared game stay intact. If a build requires updated shaders, accept **Update shaders** (or use **Game › Storage › Prepare again**).

---

## Importing & Restoring Saves

1. Open the game's page in Alpine and go to **Saves › Import save**.
2. Pick a `.zip` archive or save folder (standard save folders and archives are supported).
3. Alpine detects the save, automatically backs up your existing save, and installs the imported one.
4. Use **Saves › Restore saves** at any time to roll back.

---

## Good to Know

- **Memory:** Keep **Game settings › RAM saver** enabled and close other apps before playing. Phones with 12 GB of RAM or less are more prone to low-memory kills; builds are primarily tuned and tested on the 16 GB AYN Thor Max.
- **Dual-screen behavior:** The bottom screen dims/blacks out during gameplay so background apps cannot steal focus—tap it whenever you want controls back.
- **First-run hitches:** New areas and first-time effects compile shaders once and cache them for subsequent runs.
- **Sharing:** Please share a link to this page rather than re-uploading APKs so everyone gets the latest build, driver, and release notes.

---

## Reporting Issues & Logs

<details>
<summary><strong>How to grab and share a session log</strong></summary>

<br />

1. After a crash, tap **Share log** in the crash dialog, or copy the newest file from:
   ```text
   Android/data/dev.nxnative.android.thormesh/files/logs/
   ```
2. If the app closed unexpectedly, launch the game once more (reaching the title screen is enough) and send that log too—it records how the previous run ended.
3. Include your build number, device, and a short note on where you were and what happened.

</details>

---

> [!NOTE]
> Alpine is an independent open-source graphics and runtime project. It contains **no console software, keys, or firmware**, and works only with files you dumped from hardware you own.
>
> **Source code:** every release includes `Alpine-<version>-source.tar.gz`, the complete source that build was made from. Alpine's APK is licensed GPL-3.0-or-later as a whole; the project's own files are MIT. The "Source code (zip)" links GitHub adds automatically are only this page's files.
