**The Settings**  
&nbsp;&nbsp;&nbsp;&nbsp;[Manager Mode](#manager-mode)  
&nbsp;&nbsp;&nbsp;&nbsp;[Update](#update)  
&nbsp;&nbsp;&nbsp;&nbsp;[Mod Updates](#mod-updates)  
&nbsp;&nbsp;&nbsp;&nbsp;[Mod Dependencies](#mod-dependencies)  
&nbsp;&nbsp;&nbsp;&nbsp;[Login Credentials](#login-credentials)  
&nbsp;&nbsp;&nbsp;&nbsp;[Factorio Location](#factorio-location)  
&nbsp;&nbsp;&nbsp;&nbsp;[Mod Location](#mod-location)  
&nbsp;&nbsp;&nbsp;&nbsp;[Savegame Location](#savegame-location)  
&nbsp;&nbsp;&nbsp;&nbsp;[Scenario Location](#scenario-location)  

***

Here you can find information about all the available settings in ModMyFactory.  
To open the settings select `Edit -> Settings` in the menu or press `F12`.

### Manager Mode
***
![](http://i.imgur.com/bc1uMC3.png)  
The manager mode determines how ModMyFactory will manage your mods. Currently there are two different modes:
* **Per Factorio version**  
In this mode ModMyFactory will create a mod list for each subversion of Factorio. Note that all revisions of a subversion still share a mod list (e.g. 0.12.35 and 0.13.20 have a different list, 0.14.16 and 0.14.17 share a list).  
This means you can have multiple versions of a mod installed at the same time (e.g. RSO 2.0.16 for Factorio 0.13 and RSO 2.2.6 for Factorio 0.14). You can not have multiple versions of the same mod for the same version of Factorio installed, however (e.g. you can not have RSO 2.2.5 and RSO 2.2.6 installed at the same time). When [[updating the mods|Update-Mods]] ModMyFactory will only update to the latest version available for the same version of Factorio.  
If you want to have multiple versions of Factorio installed concurrently or you want to use an outdated version of Factorio, this mode is best suited for you.
* **Global**  
In this mode ModMyFactory will only create one mod list. This list is used for all installed versions of Factorio.  
This means you can only have one version of the same mod installed at the same time. When [[updating the mods|Update-Mods]] ModMyFactory will always update to the latest version available (depending on whether you are using the latest version of Factorio this might make the mods incompatible).  
If you are only ever playing the latest version of Factorio, this mode is best suited for you.

### Update
***
![](https://i.imgur.com/y94znlY.png)  
The settings in this section control when and how ModMyFactory will search for updates.
* **Search for updates on startup**  
If this is enabled ModMyFactory will silently search for updates when started.
* **Include prereleases when searching for updates**  
Indicates whether ModMyFactory will also search for updates that are marked as pre-release.  
Pre-releases may be less stable but contain upcoming new features.

### Mod Updates
***
![](https://i.imgur.com/TOvTuiE.png)  
ModMyFactory allows you to precisely specify its behaviour when updating mods.
* **Always keep mod updates zipped**  
With this enabled ModMyFactory will always keep updated mods inside their ZIP archive.  
Otherwise updates for mods that are extracted will also automatically be extracted (updates for mods in archives will still be kept as archives).
* **Keep old mod versions when updating**  
Normally ModMyFactory will delete the old version of an updated mod. This setting prevents this behaviour and keeps the old version present inside the mod directory.  
If this setting is disabled you have the option to enable this behaviour for special cases only. Enabling it has the same effect as enabling all the special cases.

### Mod Dependencies
***
![](https://i.imgur.com/mL6ie4M.png)  
You can control how ModMyFactory handles mod dependencies.
* **When activating a mod also activate its dependencies**  
If this setting is enabled ModMyFactory will automatically activate a mods required dependencies when activating the mod. This also affects activating the mod through a modpack or when starting the game using a [[link|Create-Links]].
* **Also activate optional dependencies**  
This option is only available if the previous option is enabled.  
When enabled, ModMyFactory will also automatically enable all installed optional dependencies of an activated mod. Missing optional dependencies will _not_ cause an error.

### Login Credentials
***
![](http://i.imgur.com/XXRRnrN.png)  
ModMyFactory can store your login credentials so you don't have to reenter them every time.  
To store them you have to check `Remember my login credentials`, enter your credentials and press `OK`. Alternatively you can also do this when ModMyFactory asks you to enter your credentials.  
If you uncheck this option and already have credentials stored, ModMyFactory will delete them from your hard drive.

Note that if you have credentials stored and reenter the settings window, your password will not be shown. This is because of security reasons.  
You _don't_ have to reenter your password on exit, just leave the box empty.

ModMyFactory expects the same credentials used at [https://factorio.com/login](https://factorio.com/login). Using forum credentials or any other ones will not work and result in a failed login.

ModMyFactory uses the [Windows Data Protection API](https://msdn.microsoft.com/en-us/library/ms995355.aspx) to securely store your credentials on hard drive. By design this encryption can never be 100% secure, so don't give out your Windows login and keep your computer clean of maleware.

### Factorio Location
***
![](http://i.imgur.com/Pu2q9yu.png)  
The Factorio location determines where ModMyFactory will place all versions of Factorio [[added in the version manager|Add-Factorio]], excluding the Steam version.  
Currently there are three different options to choose from:
* **AppData**  
ModMyFactory will store Factorio in `%AppData%\ModMyFactory\Factorio`.
* **Application directory**  
ModMyFactory will store Factorio in a folder named `Factorio` next to its executable.  
* **Select**  
ModMyFactory will store Factorio in a folder chosen by the user.  
Do _not_ point this folder to an existing folder containing Factorio. It is recommended to point this to a new empty folder.

### Mod Location
***
![](http://i.imgur.com/9oqqm8K.png)  
The mod location determines where ModMyFactory will place all mods (see [[adding mods|Add-Mods]]).  
Currently there are three different options to choose from:
* **AppData**  
ModMyFactory will store mods in `%AppData%\ModMyFactory\mods`.
* **Application directory**  
ModMyFactory will store mods in a folder named `mods` next to its executable.  
* **Select**  
ModMyFactory will store mods in a folder chosen by the user.  
Do _not_ point this folder to an existing mod folder of Factorio. It is recommended to point this to a new empty folder.

### Savegame Location
***
![](https://i.imgur.com/xHu0AVJ.png)  
The savegame location determines where ModMyFactory will place your saves.  
Currently there are three different options to choose from:
* **AppData**  
ModMyFactory will store savegames in `%AppData%\ModMyFactory\saves`.
* **Application directory**  
ModMyFactory will store savegames in a folder named `saves` next to its executable.  
* **Select**  
ModMyFactory will store savegames in a folder chosen by the user.  
Do _not_ point this folder to an existing saves folder of Factorio. It is recommended to point this to a new empty folder.

### Scenario Location
***
![](https://i.imgur.com/8r60xpg.png)  
The scenario location determines where ModMyFactory will place your scenarios.  
Currently there are three different options to choose from:
* **AppData**  
ModMyFactory will store scenarios in `%AppData%\ModMyFactory\scenarios`.
* **Application directory**  
ModMyFactory will store scenarios in a folder named `scenarios` next to its executable.  
* **Select**  
ModMyFactory will store scenarios in a folder chosen by the user.  
Do _not_ point this folder to an existing scenario folder of Factorio. It is recommended to point this to a new empty folder.