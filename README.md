# desktop-bridge

Desktop Bridge: "Open with" for Windows programs. A patch for [Winlator](https://github.com/brunodev85/winlator-app) (commit `f8a211ce7fd7`, LGPL-2.1).
Not yet confirmed to build with Gradle or tested on a device.

Tap a `.exe`, `.msi` or `.bat` in a file manager, choose **Run with Desktop Bridge**, confirm, and it starts.

## Build (works from a phone browser)
1. Create a new GitHub repository.
2. Add `desktop-bridge.patch` and `README.md` at the top level.
3. Add a file named exactly `.github/workflows/build.yml` (Add file > Create new file) and paste in its contents.
4. Open **Actions > Build APK > Run workflow**.
5. When it finishes, download `desktop-bridge-apk`, unzip it and install the APK.

## Before installing
- It uses the same app ID as official Winlator (its system files depend on that), so the two cannot be installed together.
  **Uninstalling official Winlator deletes its containers and saves. Back them up first.**
- Each build gets a new signing key unless you add the repository secret `DEBUG_KEYSTORE_BASE64`
  (a base64 Android debug keystore, alias `androiddebugkey`, passwords `android`). Without it, installing a newer
  build means uninstalling the old one. Keep that keystore private.

## Screen orientation
- Programs follow how you hold the phone.
- Started upright, the Windows desktop is tall (width and height swapped). Started sideways, it is wide.
- The desktop size is fixed while a program runs. Rotating afterwards scales it with black bars; exit and reopen to resize.
- Some games may not accept a tall desktop; start those sideways.
- On-screen controls move with the screen and are smaller when upright.

## Look
Themed with [Classic-Look](https://github.com/asanielofficial/Classic-Look): Bevel, Gel and Glass, each light or dark, in seven colors.
- Change it from the top-right menu (**Theme**, **Color**, **Dark Mode**, **Preferences…**), from Settings, or with Ctrl+, / Cmd+, on a keyboard.
- The Windows desktop inside a container takes the same colors the next time it starts. Your wallpaper is kept.
- The theme files are in `app/classic-look/`. After editing `themes.json`, run `generate.py`, then `drawables.py`. Saved choices from the old names (classic, luna, aero) carry over.
- Gloss, glow, selection and title effects follow Classic-Look's `effects`. Not drawn: the diagonal glass reflections on title bars, inactive-window selection colors, and custom per-theme effects.

## Containers
- **Balanced**, **Performance** and **Compatibility** buttons in the container editor fill in screen size, Box64 preset,
  startup selection and a few environment variables. Nothing changes until you save.
- Screen size and shader cache depend on the phone's memory. New containers start with the Balanced size and cache.
- Speed differences have not been measured.

## What happens when you open a file
- First run: asks for storage access and installs Winlator's system files.
- No container: creates one named "Default", sized for your phone. Several containers: you pick one.
- If the file's folder is not on a drive yet, its top-level folder is added as a drive in that container.
  Programs in that container can read and write there.
- If the real file location cannot be found, it offers to copy just that file to `Download/Desktop-Bridge-Opened`.
- If a container is already running, exit it first.
