**Welcome to the mtools wiki!**
![logo](https://github.com/ins1xpub/mtools/blob/master/img/logo_mtools.png)

# About 
MTOOLS is a filterscript that complements Texture Studio and provides a classic dialog interface with basic map editor functionality.

MTOOLS appeared as a result of the fact that I was missing some basic functions in Texture Studio, their list was replenished \
and the idea of ​​merging into one filterscript came up. The task of mtools is to provide more functions to mappers for more flexible work.

# Installation:
* Install latest version *[Texture Studio](https://vk.com/tip_mapper?w=page-89889560_49251374)*
* Copy the [mtools.amx](https://github.com/ins1x/mtools/tree/master/mtools-demo) file to the filterscripts folder
* Create /scriptfiles/mtools folder
* Open the server.cfg file in any editor and add mtools to filtescripts.
```
filterscripts tstudio mtools
plugins crashdetect sscanf streamer filemanager
```
Note: mtools is connected after tstudio (filterscripts tstudio mtools)

### Requirements
* SA:MP 0.3.7 R2 server or highter (DL not supported now)
* [Incognito Streamer plugin v 2.7.2](https://github.com/samp-incognito/samp-streamer-plugin/releases/tag/v2.7.2)
* **mtools** works with Texture Studio 2.0 and above
> Support for the new streamer version 2.9.4 will be added later.

# How to use:
* Run Texture Studio via samp-server.exe
* In samp client add server localhost: 7777
* Connect to the server.
* After loading, press <ALT> or type /mtools to open the main menu
* At the first start, recommended open settings section, and configure mtools for yourself

### Commands
[List of available commands](https://github.com/ins1x/mtools/wiki/Commands)
### Rcon
To make mtools only rcon available, create an empty rcon.txt test file in _/scriptfiles/mtools_