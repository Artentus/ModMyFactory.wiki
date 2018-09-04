```diff
- DISCLAIMER: The content of this page is outdated in the upcoming 1.6 update.
```

**Share Modpacks**  
&nbsp;&nbsp;&nbsp;&nbsp;[Export Modpacks](#export-modpacks)  
&nbsp;&nbsp;&nbsp;&nbsp;[Import Modpacks](#import-modpacks)  

***

ModMyFactory uses the `.fmp` file format to share modpacks.  
Files of this type will appear with a ![](https://i.imgur.com/k1bXNkl.png) icon and a description of `Factorio modpack` in Windows Explorer.

### Export Modpacks
***

You can export any amount of modpacks you crated into a `.fmp` file from within ModMyFactory.  
To do so either click on the ![](https://i.imgur.com/xPDZLsl.png) icon in the toolbar, select `File -> Export modpacks` from the menu or press `Ctrl+E`.

![](https://i.imgur.com/j72Kklu.png)

A list with all your modpacks will be shown. From there select all modpacks you want to export.  
Note that if a selected modpack contains another modpack it will automatically be exported as well, you do not have to select it specifically (but doing so will have no negative effects).

Before exporting you also have the choice to include version information into the exported file, meaning that ModMyFactory will save the version of an exported mod together with its name.  
If a `.fmp` file contains version information ModMyFactory will download the specific versions of the mods specified in the file on import. If the file does not contain version information ModMyFactory will use the newest available version for all specified mods.

### Import Modpacks
***

To import a `.fmp` file into ModMyFactory click on the ![](https://i.imgur.com/xPDZLsl.png) icon in the toolbar, select `File -> Import modpacks` from the menu or press `Ctrl+I`.  
You can also import a `.fmp` file directly from Windows Explorer by double-clicking it (ModMyFactory will launch if the app is not running).

On import ModMyFactory will create all modpacks specified in the file and add the correct mods to them. If some mods are missing ModMyFactory will atempt to download the correct version of the mod from the official mod portal. You need to be [[logged in|The-Settings#login-credentials]] with your Factorio account to be able to download mods.

Imported modpacks can cause conficts with the current configuration.  
A conflict occurrs whenever the imported file contains a mod that is already installed but differs in its version. In case of a conflict ModMyFactory will add the already present mod to the imported modpack and display an information message.  
Tip: if you are importing a `.fmp` file that does not contain version info, updating your mods beforehand will reduce the chance of conflicts.