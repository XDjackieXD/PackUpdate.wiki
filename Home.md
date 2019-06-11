Welcome to the PackUpdate wiki!

PackUpdate is a small tool to update Server-Specific Modpacks inside of MultiMC.

## Getting started
Setting up a server requires you to host a small csv file at any URL. Furthermore you should either host the mods yourself or collect a list of URLs.  

### (Alternative 1) Building the CSV file for your pack
The CSV file should contain the following fields:
* The name of the Component (should be stable across versions)
* The version of the Component
* The download URL. This should be a direct link, however PackUpdate does follow redirect. CurseForge direct download links work as well.
* the component type. Currently supported are: `mod`, `resources`, `config` and `forge`. For more information see [Component Types](Component_Types)
* (Optional, but highly recommended) A SHA-256 hash sum of the respective file
* (Optional) a semicolon separated list of flags. For more information see [Flags](Flags)

### (Alternative 2) Automate building the CSV file for your pack