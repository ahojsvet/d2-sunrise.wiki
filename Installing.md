## Requirements:
- Windows 10/11 64bit
- 100GB Free Storage
- Steam Account that owns Destiny 2

## Recommended:
- Add an exclusion of the game folder to windows defender.
- Add an exclusion or disable smart app control.

## Important
- Pick an empty folder, the game will be installed there
- The steam username is the same you use to sign in, not the on on your profile

## Installing
Use the [installer](https://github.com/stanuwu/SunriseInstaller/releases/latest).

## Manual Install
1. Download Steam Depot Downloader ([here](https://github.com/SteamRE/DepotDownloader/releases/download/DepotDownloader_3.4.0/DepotDownloader-windows-x64.zip))
2. Download both required depots to the same folder

replace `<steam-username>` with your steam username

replace `<game-data-location>` with path to where you want to download game data

wait for the first command to finish before doing the second
```bash
.\DepotDownloader.exe -app 1085660 -depot 1085661 -manifest 7180122903232116872 -dir <game-data-location> -username <steam-username> -remember-password -qr -os windows -osarch 64

.\DepotDownloader.exe -app 1085660 -depot 1085662 -manifest 2210332166360342287 -dir <game-data-location> -username <steam-username> -remember-password -os windows -osarch 64
```
3. Download the latest dll from [releases](https://github.com/stanuwu/Sunrise/releases/latest)
4. Replace the file `<game>\bin\x64\steam_api64.dll` with the downloaded file
5. Start the game through destiny2.exe in the game folder

## Linux Install
Recommended: `jetbrains-toolbox`, `clion`, `lutris`  
Tested via Lutris 0.5.22 on Fedora 44 OS

Replace `<steam-username>` with your steam username  
Replace `<game-data-location>` with path to where you want to download game data

1. Download latest DepotDownloader [release](https://github.com/SteamRE/DepotDownloader/releases)
2. unzip into desired folder (example `/home/<user-name>/depot-downloader/`)
3. Open terminal in DepotDownloader directory and perform following sequence of commands:

```bash
$ ./DepotDownloader -app 1085660 -depot 1085661 -manifest 7180122903232116872 -dir <game-data-location> -username <steam-username> -remember-password
```

```bash
$ ./DepotDownloader -app 1085660 -depot 1085662 -manifest 2210332166360342287 -dir <game-data-location> -username <steam-username>
```

_note:_ substitude `-username <steam-username>` with `-qr` if you want to log in using SteamGuard QR scanner

3. Download the latest dll from [releases](https://github.com/stanuwu/Sunrise/releases/latest)
4. Replace the file `<game-data-location>/bin/x64/steam_api64.dll` with the downloaded file
5. Obtain latest release of [Lutris](https://lutris.net/downloads) or similar software to run .exe Games on Linux
6. Leatrix setup:
    7. Add locally installed game
    8. Game Info -> Name: **Destiny 2 - Sunrise**
    8. Game Info -> Runner: **Wine (Runs Windows games)**
    9. Game Options -> Executable: `<game-data-location>/destiny2.exe`
    10. Game Options -> Wine prefix: (example `'/home/<user-name>/sunrise/wine-prefix'`)
    11. Runner Options -> Wine version: **GE-Proton (Latest) (default)**

_note:_ Enter windowed mode as soon as possible (`ALT-Enter`) to not lose Wine window process

## Clion setup
### Setup
1. Download CLion Non-Comercial version using latest release of [jetbrains-toolbox](https://www.jetbrains.com/toolbox-app/)
2. git clone https://github.com/stanuwu/Sunrise.git or fork your own repository into your desired location (example `/home/<user-name>/sunrise`)
3. Open project in CLion with `CMakeLists.txt` in root folder
### Build Project

1. Go to Settings (`CTRL-ALT-S`)
2. Go to `Build, Execution, Deployment` and `CMake`
3. Add new Profile (`ALT-Insert`) and **Enable profile**
4. Fill each field as follows:

Name: **Release**  
Build type: **Release**  
Toolchain: default Generator: **select Ninja or use default (ninja)**  
CMake options:

 ```
 -G Ninja -DCMAKE_TOOLCHAIN_FILE=$CMakeProjectDir$/linux-to-win-toolchain.cmake
 ``` 

Build directory: **build**  
Now you can build directly from CLion IDE without running cmake commands from terminal