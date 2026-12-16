# android-debloat-agent

> One `AGENTS.md` file that turns an AI coding agent (Antigravity, Claude Code, Codex, OpenCode and others) into a careful Android debloater. It connects to your phone over **ADB**, backs everything up, removes bloatware, and writes its own undo script.

**No root. No personal data deleted. Fully reversible.**

---

## What it does

You drop `AGENTS.md` into a workspace, plug in your phone, and ask your agent to follow it. The agent then:

1. **Inspects first (read-only).** Detects manufacturer, model, Android version, and your active launcher and keyboard so they are protected.
2. **Backs up everything.** Saves package lists and settings snapshots into `./backups/<model>_<timestamp>/`.
3. **Shows a plan and waits.** Packages are grouped as *Safe to Remove*, *Caution / Optional* and *Settings Changes*. Nothing runs until you approve.
4. **Applies reversible changes only.** Uses `pm uninstall -k --user 0` (keeps app data) or `pm disable-user --user 0`.
5. **Logs every step.** `recovery.md` records each package, the original state, the new state and the exact undo command. `restore.sh` / `restore.ps1` can undo everything.
6. **Verifies.** Checks `logcat` for crash loops and walks you through a quick functional check (launcher, keyboard, calls, SMS, Wi-Fi, camera).

## Safety rules built into the file

- Never runs `pm clear` or touches `/sdcard`, photos, messages, contacts or accounts.
- Never deletes anything from `/system`, `/vendor` or `/product`.
- A **hard protected list** can never be removed: system UI, telephony, SMS, Wi-Fi/Bluetooth, WebView, package installer, storage providers, the active launcher and keyboard, and Google Play Services (with a warning).
- Does not set animation scales to `0`, limit background processes to 0 or 1, or disable Play Protect, SELinux or the lockscreen.
- Explicit approval gate before any change.

## Requirements

- A computer with [ADB / platform-tools](https://developer.android.com/tools/releases/platform-tools) installed (or a local `platform-tools` folder)
- An Android phone with **Developer options** and **USB debugging** enabled (or **Wireless debugging** on Android 11+)
- An AI coding agent that can read files and run shell commands (Antigravity, Claude Code, Codex, OpenCode, etc.). The example run below was done in Google Antigravity.
- `git`, to clone the repo

## Quick start

1. **Clone the repo**
   ```bash
   git clone https://github.com/kaushalsahu07/android-debloat-agent.git
   cd android-debloat-agent
   ```
2. **Enable USB debugging** on the phone: *Settings → About phone → tap Build number 7 times → Developer options → USB debugging*.
3. **Connect the phone.** Pick one:

   **Option A: USB cable.** Plug it in and accept the "Allow USB debugging" prompt.

   **Option B: Wireless debugging (Android 11+, no cable).** Put the phone and computer on the same Wi-Fi, then:
   1. On the phone: *Developer options → Wireless debugging → turn on*.
   2. Tap **Pair device with pairing code**. It shows an IP, a pairing port and a 6-digit code.
   3. On the computer:
      ```bash
      adb pair <ip>:<pairing-port>
      # enter the 6-digit code when asked
      ```
   4. Go back to the main Wireless debugging screen and use the IP and port shown there (this port is different from the pairing port):
      ```bash
      adb connect <ip>:<port>
      ```
   Keep the screen on while it runs, because a sleeping phone can drop the Wi-Fi connection. The agent pins the device by its serial, which for wireless is `<ip>:<port>`.

4. **Check the connection:**
   ```bash
   adb devices -l
   ```
5. **Open the cloned folder in your AI coding agent** and point it at `AGENTS.md` (see below).
6. **Review the categorized plan**, approve what you want, and let it run.
7. **Reboot once** and confirm calls, SMS, Wi-Fi, camera and the keyboard work.

## Point your agent at `AGENTS.md`

This works with any coding agent that can read a file and run shell commands, such as **Antigravity, Claude Code, Codex, OpenCode** and similar tools. Start your agent inside the cloned folder and use this prompt:

```text
Read AGENTS.md in this folder and follow it on my connected Android phone.
Do read-only discovery and the backup first, then show me the plan
(Safe to Remove / Caution / Settings Changes) and wait for my approval
before changing anything.
```

Some agents load `AGENTS.md` automatically. Others don't, which is why the prompt names the file explicitly. If your agent uses a different instructions file (for example `CLAUDE.md`), you can still just give it the prompt above.

The agent needs permission to run `adb` commands. Approve them one by one at first so you can see what it does.

## Undoing changes

Everything is reversible.

```bash
# Bring back one removed app
adb shell cmd package install-existing <package>

# Re-enable one disabled app
adb shell pm enable <package>

# Undo everything
./restore.sh        # or restore.ps1 on Windows
```

`recovery.md` lists each change with its exact undo command. A factory reset also restores all system apps.

## Example run (OPPO / ColorOS, MediaTek)

| Result | Count |
| --- | --- |
| Packages uninstalled (`pm uninstall -k --user 0`) | 24 |
| Packages disabled (`pm disable-user --user 0`) | 7 |

Examples removed: an Avast offerwall, Facebook background stubs, MediaTek debug loggers, OPPO telemetry, travel-SIM roaming stubs and stock Music/Video apps.

### Known limits on this device

- **ColorOS blocked some changes.** Settings writes (privacy toggles, `0.5x` animation scales) and app-ops restrictions failed with `SecurityException` because the ADB shell user lacked `WRITE_SECURE_SETTINGS` / `UPDATE_APP_OPS_STATS`.
- **Some system apps refused removal.** OPPO App Market and Game Center are protected by ColorOS.
- **Full dexopt was partial.** `bg-dexopt-job` stopped early with a permission error.

So the speed-up here comes from removing background bloatware, not from the settings tweaks. Results vary by brand and Android version.

## Brand notes

`AGENTS.md` includes package guidance for **Xiaomi/Redmi/POCO, Samsung, OPPO/Realme/OnePlus, Vivo/iQOO** and Google apps. Package names change between firmware versions, so the agent should only propose packages that actually exist on your device.

> ⚠️ On Xiaomi (MIUI/HyperOS) never remove `com.miui.securitycenter` or `com.xiaomi.finddevice`. This can cause a bootloop. The file already protects them.

## Disclaimer

This is a community-built workflow, not an official tool. It is designed to be safe and reversible, but you use it at your own risk. **Back up your data first** and test on a non-critical device if you can. Do not remove packages you do not understand.

## Contributing

Found a safe-to-remove package for another brand or firmware version? Open a PR with the device model, Android version, the package name and what it does.

## Author

Built by [Kaushal Sahu](https://sahukaushal.tech) · GitHub [@kaushalsahu07](https://github.com/kaushalsahu07)
