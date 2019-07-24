PackUpdate is a small tool to update Server-Specific Modpacks inside of MultiMC.

## Getting started
Setting up a server requires you to host a small csv file at any URL. Furthermore you should either host the mods yourself or collect a list of URLs.  

### (Alternative 1) Building the CSV file for your pack

Create a zip file for all of your config files. The config files should reside at the root of the zip file.  
Optionally create a second file for all non-config resources.

Next, create the CSV file

The CSV file should contain the following fields for each mod, the config.zip and the resources.zip:
* The name of the Component (should be stable across versions)
* The version of the Component
* The download URL. This should be a direct link, however PackUpdate does follow redirect. CurseForge direct download links work as well.
* the component type. Currently supported are: `mod`, `resources`, `config` and `forge`. For more information see [Component Types](Component-Types)
* (Optional, but highly recommended) A SHA-256 hash sum of the respective file
* (Optional) a semicolon separated list of flags. For more information see [Flags](Flags)

Additionally you might want to add Forge. Forge needs special handling and therefore is its own component type. You must also specify the component version, for example (Latest Stable as of the time of this writing) `1.12.2-14.23.5.2768`. Alternatively you can specify a direct download link. This must be the forge installer jar.

Finally the CSV file should be put on some kind of Webserver (Dropbox and similar should work as well).

### (Alternative 2) Automate building the CSV file for your pack
TBD.

### Creating the Minecraft instance
Create a new instance in MultiMC and drop the UpdaterUpdater.jar in its directory. Adjust settings as you want (and install forge!). Then set the Pre-Launch hook to `"$INST_DIR/UpdaterUpdater.jar" <url of your csv>`. Now you should launch your game and test if it works. If you want you can opt into beta releases by changing the `beta` value in `$INST_MC_DIR/packupdate/updater.properties` to `true`. Alternatively you can use the PackUpdate jar directly, however this makes updating PackUpdate itself much harder.

### Exporting the MultiMC instance
Use MultiMCs feature to export the instance. Make sure to include the following:
* `instance.cfg`
* `mmc-pack.json`
* `UpdaterUpdater.jar`
* `packupdate/updater.properties` if you have changed anything

### Setting up the server
Firstly create a new empty directory for the server to reside in. Change to that directory and run packupdate with the `server` subcommand and the pack URL as parameter. PackUpdate will now install all mods into the current directory. If the pack contains a `forge` component, it will also install Minecraft Forge and the `minecraft_server.*.jar`. Re-Run this command to update the server. If you have a launch script, it can be a good idea to add that command to run before the server launches.