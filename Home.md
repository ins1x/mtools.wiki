See our new project **[Mappingwiki](https://bitbucket.org/1nsanemapping/mappingwiki/wiki/Home)** :bookmark:
![logo](https://github.com/ins1xpub/mtools/blob/master/img/logo_mtools.png)

# About 
MTOOLS is a filterscript that complements Texture Studio and provides a classic dialog interface with basic map editor functionality.

### Fast installation
* Download a ready snapshot with [Texture Studio 2.1 + mtools](https://drive.google.com/file/d/1_bN9u0y4VgE7pq7dgx_BI_u36dQqQxlT/view?usp=sharing) 
* Unpack archive and run samp-server.exe, connect to localhost in client
### Manual installation
* Install latest version *[Texture Studio](https://vk.com/tip_mapper?w=page-89889560_49251374)*
* Copy the [mtools.amx](https://github.com/ins1x/mtools/tree/master/mtools-demo) file to the filterscripts folder
* Create /scriptfiles/mtools folder
* Open the server.cfg file in any editor and add mtools to filtescripts.
```
filterscripts tstudio mtools
plugins crashdetect sscanf streamer filemanager
```
Note: mtools is connected after tstudio (filterscripts tstudio mtools)

# How to use:
* Run Texture Studio via samp-server.exe
* In samp client add server localhost: 7777
* Connect to the server.
* After loading, press <ALT> or type /mtools to open the main menu
* At the first start, recommended open settings section, and configure mtools for yourself

### Commands
[List of available commands](https://github.com/ins1x/mtools/wiki/Commands)
