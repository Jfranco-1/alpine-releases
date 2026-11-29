# Alpine test builds

Alpine is a test build of Banana Native for **The Legend of Zelda: Ocarina of Time** on the **AYN Thor Max** (Snapdragon 8 Gen 2, Adreno 740). Each release here is one test build: the app (APK) and a tester bundle with the GPU driver and the tester guide.

Anyone with a Thor Max and their own dump is welcome to test. Share this page rather than the files, so everyone gets the newest build and its notes.

The app contains no game files, keys or firmware. You need your own dump of the game, made from your own console.

## Install

1. Download the newest release's APK (or the tester bundle, which also holds the Turnip driver and the full guide).
2. Install it. On its first start the app installs the bundled Turnip driver and picks it as the default.
3. Add the game from your dump (a dump folder or a .nup file), then tap **Prepare**. It builds the game's pack and shaders; keep the phone charging.
4. Close other apps, then tap **Play**. The first run stutters while pipelines are made; judge speed from the second run.

**Never uninstall the app to install a build:** uninstalling deletes your saves and the prepared game. Every build here installs over the one before. If Android refuses an update, send us the message instead.

## Updates

The app checks this page each time it starts. When there is a newer build it shows its notes with an **Update** button; Android asks you to confirm (the first time, to allow installs from the app). **Settings › Updates › Check for updates** checks at once. Updates install over your app, so saves and the prepared game stay. If a build needs new shaders, its notes say so: accept **Update shaders**, or go to the game's page › **Storage** › **Prepare again**.

## Importing a save

Tap the game, open **Saves › Import save**, and pick a .zip or a save folder. The app finds the save inside (another emulator's save folder works too), shows what it found, backs up your current save, then puts the imported one in place. **Saves › Restore saves** undoes it.

## Good to know

- Keep **Game settings › RAM saver** on, and close other apps before playing: the game needs most of the phone's memory.
- The bottom screen goes black while you play, so the app behind it cannot take over. Tap it to get the controls back.
- Castle Town runs at about 10-15 fps; lighter areas at 25-30. Frame generation pauses where the GPU has no room to spare.
- The first visit to a new area can hitch briefly while it compiles; the next visit is smooth.
- Only the Thor Max with the bundled Turnip driver is tested. Phones with 12 GB of RAM or less are more likely to run out of memory.

## Reporting

Send the log after each session, crash or not: **Share log** in the crash dialog, or the newest file in `Android/data/dev.nxnative.android.thormesh/files/logs/`. After a crash, start the game once more (the title screen is enough) and send that log too: it records how the previous run ended. Add a sentence on what you did and what you saw.
