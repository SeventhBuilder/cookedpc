# Ni Zhan client v155

The full game client, version 1.0.1.155, split into 7-Zip files.

**Download: https://github.com/armangido/cookedpc/releases/tag/v155**

- `NiZhan_Client.7z.001`: launcher, program files, movies and settings
- `CookedPC_*.7z.*`: game data (maps, characters, weapons and so on)

## Space needed

- Download: about 59 GB
- Installed: about 106 GB
- Keep about 165 GB free while installing. You can delete the downloaded files afterwards.

## How to install

1. Download **every** file from the release into one folder.
2. Install [7-Zip](https://www.7-zip.org/).
3. Make a new empty folder for the game, for example `D:\NiZhan`.
4. In the download folder, select all the files that end in `.7z.001`, then right-click > 7-Zip > Extract files...
5. Choose your game folder, and untick the option that adds a separate subfolder for each archive.
6. Start the game with `TCLS\Client.exe`.

You only open the `.001` files. 7-Zip finds `.002`, `.003` and so on by itself.

When it is done, the game folder should contain `TCLS`, `Binaries` and `TGame`, and `TGame` should contain `CookedPC`.

## Check your download (optional)

`SHA256SUMS.txt` lists the SHA-256 of every file. If 7-Zip reports an error, download the damaged file again.
