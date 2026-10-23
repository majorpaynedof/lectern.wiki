# Building from Source

## Windows

### Requirements

- [Flutter](https://docs.flutter.dev/get-started/install/windows), stable channel.
- **Visual Studio 2022 or 2026** with the **Desktop development with C++** workload.
- Windows **Developer Mode** turned on (Settings → System → For developers). Flutter needs it for plugins.
- [Git](https://git-scm.com/).

### Build and run

```
git clone https://github.com/majorpaynedof/lectern.git
cd lectern
flutter create --platforms=windows --project-name lectern .
powershell -ExecutionPolicy Bypass -File installer\patch-windows-runner.ps1
flutter run -d windows
```

- `flutter create .` only adds missing platform files. It never overwrites Lectern's code.
- The patch script hooks Lectern's own Windows code into the build: media controls, the Windows audio player, the app's name and ID, and the bundled Visual C++ runtime. It's safe to run again.

### Building the installer

Install [Inno Setup](https://jrsoftware.org/isinfo.php) once:

```
winget install JRSoftware.InnoSetup
```

Then run:

```
powershell -ExecutionPolicy Bypass -File installer\build-installer.ps1
```

The installer is written to `installer\output\Lectern-Setup-<version>.exe`.

### Common build problems

| Error | Fix |
|---|---|
| `Cannot open source file ... cpp_client_wrapper` | Run `flutter clean`, then `flutter pub get`, then build again. This happens after switching between `flutter run` and a release build. |
| `Building with plugins requires symlink support` | Turn on Windows Developer Mode. |
| `An Application Control policy has blocked this file` | Smart App Control is blocking your unsigned build. Turn it off on your development PC. |
| `error STL1011 ... experimental/coroutine` | Run the patch script again. It switches the Windows code to C++20. |

## Linux (development)

```bash
sudo apt install clang cmake ninja-build pkg-config libgtk-3-dev \
                 libmpv-dev mpv libsecret-1-dev libjsoncpp-dev
flutter create --platforms=linux --project-name lectern .
flutter run -d linux
```

Windows-only features (media controls and the xHE-AAC player) aren't available on Linux.

## Project layout

```
lib/
  api/abs_api.dart          every Audiobookshelf API call
  state/                    session, player, downloads, media controls, themes
  screens/                  each page of the app
  widgets/                  covers, cards, mini player
windows/runner/
  media_controls.cpp        Windows media keys and Quick Settings tile
  windows_player.cpp        Windows' own media player (xHE-AAC and others)
installer/                  build script, runner patch, Inno Setup script
```

Pull requests are welcome. For anything big, please open an issue first so we can talk about the approach.
