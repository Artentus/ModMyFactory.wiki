**Create Links**  
&nbsp;&nbsp;&nbsp;&nbsp;[Create Links automatically](#create-links-automatically)  
&nbsp;&nbsp;&nbsp;&nbsp;[Create Links manually](#create-links-manually)  
&nbsp;&nbsp;&nbsp;&nbsp;[Remarks on updating Factorio](#remarks-on-updating-factorio)  

***

Links allow you to directly start Factorio with a specific modpack enabled without having to launch the ModMyFactory GUI.  
Using links switching between different mod configurations becomes a zero-effort job.

### Create Links automatically
***

ModMyFactory will auto-generate links for you.  
To create a link from within ModMyFactory click the ![](https://i.imgur.com/z9NNBh9.png) icon in the toolbar, select `File -> Create link` from the menu or press `Ctrl+L`.

![](https://i.imgur.com/7oc7JkV.png)

In the dialog that will show up select the version of Factorio you want the link to start with the combobox at the top. Selecting the special entry `Latest installed version` will always start the latest version installed at the time of execution (this works with the steam version). Enabling the `Use exact version` option will take all three parts of the version into consideration instead of only the first two. Only check this if you have multiple different subversions of the same main version installed as it may cause problems when updating (see [remarks](#remarks-on-updating-factorio)).  

Then, optionally, select a modpack you want Factorio to be started with. Note that you can only select one modpack, should you want to enable multiple modpacks put them inside another modpack and start this one instead.  

As of version 1.6 it is also possible to directly load into a specific savegame and to start the game with custom arguments. Please note that using these options with the Steam version of Factorio will cause Steam to show a message every time you start the game. If this annoys you but you still want to make use of the feature please use the standalone version of Factorio.

### Create Links manually
***

You can also create links manually if you wish. You can also use this information to edit existing link.

Start off by creating a link that points to `ModMyFactory.exe`. It is important to point it to ModMyFactory, do not point it to Factorio.  
To this link, add these command line parameters
* `--factorio-version="VERSION"`
* `--modpack="NAME"`
* `--savegame="SAVE"`

where `VERSION` is either a valid two or three part version number (e.g. `0.16`, `0.14.21`), the string `latest` to start the latest available version or the string `steam` to start the Steam version,  

`NAME` is the name of an existing modpack (optional)  

and `SAVE` is the file name of a savegame (optional).

### Remarks on updating Factorio
***

When you update Factorio this will break all links referring directly to that version. To repair those links you can recreate them or follow the instructions of the paragraph above.  
If you want to avoid this either use the special `Latest` version or the Steam version, which are not affected by this, or do not check the `Use exact version` option (in this case, the link will only break if the main version of Factorio changes but not with minor updates).