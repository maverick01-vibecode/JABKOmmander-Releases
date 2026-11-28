# JABKOmmander downloads

Public downloads for JABKOmmander, a native dual-pane macOS file manager. Source code is maintained privately.

[Open the releases page](https://github.com/maverick01-vibecode/JABKOmmander-Releases/releases) to find published versions.

The current release is **0.1.27 (build 28)** for **Apple Silicon Macs running macOS 11 or later**. Download the app ZIP under Assets, unzip it, and move JABKOmmander.app to Applications. Intel Macs are not supported by this build.

The app uses a local signing certificate and is not Apple-notarized, so macOS may require explicit approval on first launch.

**Version 0.1.27 adds in-app updates.** Choose **Check for Updates… → Download and Install → Install and Relaunch**. The app checks daily while running; use **Automatically Check for Updates** in its menu to turn this off. Downloading and restarting require your confirmation. Updates are verified against the existing signing certificate, and the previous app is kept for recovery.

**Users of 0.1.26 or earlier must install 0.1.27 manually once.** Later releases can be installed inside JABKOmmander, without visiting GitHub. The containing folder must be writable by your account; if necessary, install into Applications inside your home folder. The updater does not require administrator privileges or disable macOS security protections. macOS opening and privacy approvals may still appear because the app is not notarized.

### If macOS blocks JABKOmmander

This release is locally signed but is not Apple-notarized. If macOS says Apple could not verify JABKOmmander is free of malware, follow these steps for the app downloaded from this repository:

1. Click **Done** in the warning (not **Move to Bin**).
2. Open **System Settings → Privacy & Security**.
3. Scroll down to the message about JABKOmmander and click **Open Anyway**.
4. Authenticate if asked, then confirm **Open**.

On macOS 11–12, use **System Preferences → Security & Privacy → General → Open Anyway** instead. If the button is missing, try opening the app again and return to settings. A managed Mac may require help from its administrator.

This approves this app; you do not need to disable Gatekeeper or run Terminal commands. See [Apple’s opening instructions](https://support.apple.com/en-us/102445).
