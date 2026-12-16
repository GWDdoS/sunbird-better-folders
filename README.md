# Better Folders for Sunbird

A port of [Equicord's Better Folders](https://github.com/Equicord/Equicord/tree/main/src/plugins/betterFolders) to [Sunbird](https://github.com/sunbird-tools/sunbird), the plugin platform for Discord Phoenix. Unofficial, and not affiliated with Sunbird, Equicord or Discord.

## What it does

- Shows the servers of open folders in extra sidebar columns beside the server list. One column by default; the **Folder columns** setting spreads open folders over up to four, one each in turn in the list's order (this fork's addition).
- Keeps one folder open at a time, opens or closes a server's folder when you switch to it, or closes all folders when you go to another server or Home. Each is a setting, off by default.
- Names a server's folder in its tooltip and right-click menu.

## What it needs

The sidebar and the settings that open and close folders use functions the official Sunbird does not have. `sunbird-better-folders.patch` adds them, so you have to build Sunbird yourself. On the official Sunbird those settings do nothing and the rest still works.

The sidebar was written and tested on Windows (Discord 2.0.100825). This fork's patch also enables it on macOS and Linux, which is **untested**: only the platform gate changed, and the code that finds Discord's functions is the same on every platform. The multi-column layout is untested everywhere. If a locator misses, the log says `folder sidebar: ... no second column` and the rest of the plugin keeps working.

## Install

1. Get Sunbird at the commit the patch was made for, and apply it:

   ```sh
   git clone https://github.com/sunbird-tools/sunbird
   cd sunbird
   git checkout 1bdb51fca03045775a9509744d8b0505ead288ba
   git apply path/to/sunbird-better-folders.patch
   ```

2. Build it with Rust:

   ```sh
   cargo build --release -p phoenix-loader -p phoenix-inject
   ```

3. Copy `plugins-js/better-folders.js` to `%LOCALAPPDATA%\DiscordPhoenix\sunbird\plugins`.
4. Quit Discord, then start it from the `sunbird` folder with the build:

   ```powershell
   .\target\release\phoenix-inject.exe .\target\release\phoenix.dll
   ```

### macOS

Install Sunbird the normal way first, so `~/Library/Application Support/Sunbird/Sunbird.app` exists. Apply the patch as above, then:

```sh
scripts/dev-macos.sh release
```

It builds `libphoenix.dylib`, copies it next to `Sunbird.app` and relaunches it. Copy `plugins-js/better-folders.js` to `~/Library/Application Support/libdiscord/sunbird/plugins/`. `scripts/dev-macos.sh logs` should show `folder sidebar: hooked the folders`, and `scripts/dev-macos.sh sigscan` runs the locators against your Discord build if it doesn't.

## Credits and licenses

- `plugins-js/better-folders.js`: [GPL-3.0-or-later](plugins-js/LICENSE-GPL-3.0). The original is by juby, AutumnVN and Nuckyz for Vencord, with changes by Equicord.
- `sunbird-better-folders.patch`: [EUPL-1.2](LICENSE-EUPL-1.2), the same as Sunbird, which it changes.
