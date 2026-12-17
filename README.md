# Ni Zhan client v155

In preparation for beta testing the server and see 
which natives crashes and gets hit so it can be 
ported faithfully from the v155
The full game client, version 1.0.1.155, split into 7-Zip files.

**Download: https://github.com/armangido/cookedpc/releases/tag/v155**

- `NiZhan_Client.7z.001`: launcher, program files, movies and settings
- `CookedPC_*.7z.*`: game data (maps, characters, weapons and so on)

## Easy install (recommended)

1. Download only [Install.bat](https://github.com/armangido/cookedpc/releases/download/v155/Install.bat).
2. Double-click it. If Windows warns about an unknown publisher, click **More info > Run anyway**.
3. Choose an install folder, or press Enter for `D:\NiZhan`.
4. Wait until it says **Done**, then start the game with the **Ni Zhan** shortcut on your desktop.

It downloads about 59 GB, checks every file and unpacks it for you. You need Windows 10 or newer and about 110 GB of free space.

**If it stops, run `Install.bat` again and choose the same folder.** It continues where it left off. Don't delete the `_download` folder until it is done.

## Manual install

You need about 165 GB of free space: 59 GB for the download and 106 GB for the game.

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
