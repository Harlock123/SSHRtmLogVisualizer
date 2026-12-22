<!-- The start of every tagged release's notes (build.yml puts it before GitHub's generated changelog). -->
## Install

One download per system, with everything inside (no .NET to install).

- **Windows** (`win-x64`, `win-arm64`, `win-x86`): unzip and run `SSHRtmLogVisualizer.exe`.
- **macOS** (`osx-arm64` for Apple silicon, `osx-x64` for Intel): untar and open `SSHRtmLogVisualizer.app` (drag it to Applications if you like). It isn't signed with an Apple developer ID, so the first time macOS won't open it: choose **Done**, then open **System Settings › Privacy & Security**, scroll down to the note about SSHRtmLogVisualizer and click **Open Anyway** (and **Open Anyway** again, with your password). After that it opens like any other app. If macOS says instead that it "is damaged and can't be opened", it isn't: in Terminal, in the folder the app is in, clear the download mark once, then open it:
  ```bash
  xattr -dr com.apple.quarantine SSHRtmLogVisualizer.app
  ```
- **Linux** (`linux-x64`, `linux-arm64`, `linux-arm`): untar and run `./SSHRtmLogVisualizer`. To put it in the app launcher with its icon, run `./SSHRtmLogVisualizer install-desktop` once.

`SSHRtmLogVisualizer --version` prints the version.
