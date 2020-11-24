**Welcome to the mtools wiki!**
![logo](https://github.com/ins1xpub/mtools/blob/master/img/logo_mtools.png)

# Installation:
* Install latest Texture Studio
* Copy the mtools.amx file to the filterscripts folder
* Create /scriptfiles/mtools folder
* Open the server.cfg file in any editor and add mtools to filtescripts.
Note: mtools is connected after tstudio (filterscripts tstudio mtools)\
>In the current version, mtools works with Texture Studio 2.0 and above!!

### Requirements
* SA:MP client 0.3.7 
* Reccomended screen resolution no less 1024x768

# How to use:
* Run Texture Studio
* Once you get them, press <ALT> key or type /mtools command.
* Now you are open mtools main menu.
* Next, select items depending on what do you want to do.
* At the first start, it is recommended to go to the settings and set the options convenient for you
>Options are not saved in the demo version!

## Example Server.cfg 

**gamemode0** bare 1\
**filterscripts** tstudio mtools\
**plugins** crashdetect sscanf streamer filemanager\
**stream_distance** 600.0\
**stream_rate** 1000

### Rcon
To make mtools only rcon available, create an empty rcon.txt test file in _/scriptfiles/mtools_