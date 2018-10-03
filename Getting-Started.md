**Getting Started**  
&nbsp;&nbsp;&nbsp;&nbsp;0. [Create a Backup](#0-create-a-backup)  
&nbsp;&nbsp;&nbsp;&nbsp;1. [Download ModMyFactory](#1-download-modmyfactory)  
&nbsp;&nbsp;&nbsp;&nbsp;2. [Install ModMyFactory](#2-install-modmyfactory)  
&nbsp;&nbsp;&nbsp;&nbsp;3. [Configure ModMyFactory](#3-configure-modmyfactory)  
&nbsp;&nbsp;&nbsp;&nbsp;4. [Add Factorio](#4-add-factorio)  
&nbsp;&nbsp;&nbsp;&nbsp;5. [Add Mods](#5-add-mods)  
&nbsp;&nbsp;&nbsp;&nbsp;6. [Create Modpacks](#6-create-modpacks)  
&nbsp;&nbsp;&nbsp;&nbsp;7. [Create Links](#7-create-links)  
&nbsp;&nbsp;&nbsp;&nbsp;8. [Play!](#8-play)  

***

This is the getting started guid for ModMyFactory.  
Here you will be taken through the process of installing ModMyFactory and setting things up to play Factorio step by step.

### 0. Create a Backup
***

This step is technically not required but highly recommended.

Back up all your personal data from Factorio. This includes primarily your savegames and your scenarios (if you have created any) but you can also back up your mods.  
It is important to choose a backup location that is indepandant from all other Factorio related files, otherwise the backup may also get damaged.

### 1. Download ModMyFactory
***

The latest version of ModMyFactory is available [here](https://github.com/Artentus/ModMyFactory/releases/latest).  
Make sure to download the ZIP archive containing the binaries, do _not_ download the source code. The archive is always named in the pattern `ModMyFactory_X.Y.Z`.

You can also get older versions from [the releases section](https://github.com/Artentus/ModMyFactory/releases) but keep in mind that only the latest version is officially supported (prereleases excluded).

### 2. Install ModMyFactory
***

Extract the downloaded archive to any folder on your hard drive.  
This can be inside Program Files (e.g.`C:\Program Files\ModMyFactory`) but also any other location except network drives.

To complete the installation start ModMyFactory once. This will register a few things in the registry.

You may also want to create a link to ModMyFactory inside the start menu. This is either in
* `C:\ProgramData\Microsoft\Windows\Start Menu\Programs` for all users or
* `%appdata%\Microsoft\Windows\Start Menu\Programs` for the current user only.

### 3. Configure ModMyFactory
***

Access the settings by selecting `Edit -> Settings` in the menu or pressing `F12`.  
In there set your manager mode to `Per Factorio version` if you plan to use multiple installations of Factorio or to `Global` if you plan to only use one installation.  
Also choose the location where you want Factorio and your mods to be stored. Do _not_ point this to existing Factorio installations or existing mod folders, doing this _will_ break things.

You can read more about the settings [[here|The-Settings]].

### 4. Add Factorio
***

To add Factorio to ModMyFactory open the version manager by clicking on the ![](http://i.imgur.com/YC52wp9.png) icon in the toolbar, selecting `Edit -> Version manager` in the menu or pressing `F6`.

To add a fresh Factorio installation either download one directly through ModMyFactory or download one from [the official website](https://www.factorio.com/download). Make sure you choose the ZIP package, not the installer, and also make sure to download it for the correct platform (32 bit or 64 bit).

If Factorio is already installed on your computer you can use this installation instead.
* To add an installation that comes from the official website select the bottom most folder that contains the `bin` and `data` folders.  
This will copy the entire installation and contained saves, scenarios and mods to the managed directories specified in [[the settings|The-Settings#factorio-location]]. The installation will not be touched and can still be used, however changes made there are independant from the imported managed installation.
* Adding Factorio from Steam is even easier. ModMyFactory will automatically search for the Steam version if instructed and add it if possible.  
When first adding the Steam version ModMyFactory will create a backup of your saves, scenarios and mods in `%appdata%/Factorio-old` before importing all of the files and connecting the installation to ModMyFactory.

After you have added Factorio you can give the newly added installation a unique name to better identify it.

You can read more about adding Factorio [[here|Add-Factorio]].

### 5. Add Mods
***

If the Factorio installation you selected in [step 4](#4-add-factorio) contained any mods they will have been added to ModMyFactory already.

To add more mods click the ![](https://i.imgur.com/7dAss03.png) icon in the toolbar or select `File -> Add mods` in the menu.  
ModMyFactory allows you to download mods directly from the official mod portal, to add them from ZIP archives and to add extracted mods from a folder.

You can read more about adding mods [[here|Add-Mods]].

### 6. Create Modpacks
***

To create a new empty modpack click the ![](https://i.imgur.com/b1EM2Yt.png) icon in the toolbar, select `File -> New modpack` in the menu, press `Ctrl+N` or simply drag some mods into an empty area on the right side.  
You can add mods _and_ other modpacks to a modpack by using drag and drop. When activating/deactivating a modpack all mods and modpacks contained in it will also be activated/deactivated.

You can read more about creating modpacks [[here|Create-Modpacks]].  
You can also [[import modpacks|Share-Modpacks#import-modpacks]].

### 7. Create Links
***

You may create links for all diffecent modpacks you use to directly start the game with them enabled.  
To create a link click the ![](https://i.imgur.com/z9NNBh9.png) icon in the toolbar, select `File -> Create link` from the menu or press `Ctrl+L`. On the following dialog select the version of Factorio you want to start and optionally a modpack and a savegame you want to start it with, then click `Create`.

You can read more about creating links [[here|Create-Links]].

### 8. Play!
***

That's it, you have successfully set up ModMyFactory.  
To play Factorio either select the modpacks you want to play with and then click ![](https://i.imgur.com/OGstsFs.png) `Start game` or just use a link you crated in [step 7](#7-create-links).