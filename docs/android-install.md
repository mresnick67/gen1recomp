# Get it on your Android phone — step by step

Two paths: **A** if someone already gave you the APK file (5 minutes,
any computer or none), **B** if you want to build the APK yourself from
this project (a Mac with ~10 GB free; other OSes work but the exact
commands below are macOS).

Either way you also need your **own, legally obtained** Pokémon Red or
Blue ROM (a 1 MB `.gb` file). The app ships no game data — it rebuilds
everything from *your* cartridge dump and verifies it first.

---

## Path A — install a pre-built APK

1. Get `gen1recomp.apk` onto the phone (email it to yourself, Google
   Drive, USB cable — anything).
2. Tap the file in your Files/Downloads app. Android will warn that it's
   from outside the Play Store and ask you to **allow installs from this
   source** — allow it for that one app, then tap **Install**.
3. Open the game. On the **RED** tab tap **Import ROM**, pick your `.gb`
   file in the file browser, wait ~10 seconds, tap **Play Red**.

That's it. (Your phone may call the setting "Install unknown apps" —
it's under Settings → Apps → the app you opened the APK from.)

## Path B — build the APK yourself (macOS)

Everything is copy-paste into the **Terminal** app. Steps 1–3 are
one-time setup (~6 GB of downloads).

1. **Install the Java runtime** (build tooling needs Java 17; this
   variant never asks for your password):

   ```sh
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"  # skip if you have Homebrew
   brew install openjdk@17
   ```

2. **Install the Android SDK + NDK** (the exact versions this project
   pins — the first line tells the tools where Java lives):

   ```sh
   export JAVA_HOME="$(brew --prefix openjdk@17)/libexec/openjdk.jdk/Contents/Home"
   SDK=~/Library/Android/sdk
   mkdir -p "$SDK/cmdline-tools"
   curl -fsSL -o /tmp/cmdtools.zip "https://dl.google.com/android/repository/commandlinetools-mac-11076708_latest.zip"
   unzip -q -o /tmp/cmdtools.zip -d "$SDK/cmdline-tools"
   mv "$SDK/cmdline-tools/cmdline-tools" "$SDK/cmdline-tools/latest"
   yes | "$SDK/cmdline-tools/latest/bin/sdkmanager" --licenses
   "$SDK/cmdline-tools/latest/bin/sdkmanager" "platform-tools" "platforms;android-34" "build-tools;34.0.0" "ndk;25.2.9519653"
   ```

3. **Point the build at Java 17** (add to every new Terminal window, or
   put it in `~/.zshrc`):

   ```sh
   export JAVA_HOME="$(brew --prefix openjdk@17)/libexec/openjdk.jdk/Contents/Home"
   export ANDROID_SDK_ROOT=~/Library/Android/sdk
   ```

4. **Build** — from this project's folder (type `cd `, drag the folder
   onto the Terminal window, press return):

   ```sh
   scripts/build_android.sh
   ```

   First build compiles the whole engine (15–40 minutes). The APK lands
   in `gen1recomp/dist/android/debug/`.

5. **Install it** — either send that APK to the phone and follow Path A,
   or with the phone plugged in and **USB debugging** enabled
   (Settings → About phone → tap **Build number** 7 times → back →
   System → Developer options → USB debugging):

   ```sh
   ~/Library/Android/sdk/platform-tools/adb install -r gen1recomp/dist/android/debug/*.apk
   ```

## Pokéwalker on Android

In-game **mod manager → POKEWALKER → options → SYNC STEPS on**. On
Android 10+ a **"Allow to access your physical activity?"** prompt
appears — allow it. Steps come from the phone's built-in hardware step
counter (no Health/Fit app needed) and are counted even while the game
is closed. Two honest caveats:

- Steps between a **phone reboot** and your next sync aren't credited
  (the hardware counter resets; the bridge re-anchors rather than
  guessing).
- The very first sync only sets the starting point — steps start
  counting from the moment you enable the option.

## When things go wrong

| Symptom | Fix |
|---|---|
| Build fails: "APP_BUILD_SCRIPT points to an unknown file" | Your project folder path contains a space — the current build script handles this automatically (it shadow-builds from a temp folder), so update the project; or move the folder to a path without spaces |
| "App not installed" / install silently fails | An older build with a different signature is installed — uninstall it first |
| `sdkmanager: command not found` | Step 2's `mv` line didn't run — the tools must live at `cmdline-tools/latest` |
| Build fails mentioning Java version | `echo $JAVA_HOME` — redo step 3 in this Terminal window |
| Build fails mentioning NDK | Re-run step 2's last command; the NDK download is large and can fail quietly |
| No permission prompt on SYNC STEPS | Android 9 or older — none is needed; just walk |
| Steps never arrive | Does the phone have a step sensor? (Almost all do.) Check Settings → Apps → the game → Permissions → Physical activity → Allowed |
