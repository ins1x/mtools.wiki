![logo](https://github.com/ins1xpub/mtools/blob/master/img/logo_mtools.png)

# Friendly Asked Questions (FAQ)

**Q: What is mtools, is it a full-fledged map editor?**  
A: mtools is a filterscript that complements Texture Studio and provides a classic dialog interface.  
mtools gives mappers more opportunities to improve performance. mtools is a script that complements and extends the capabilities of Texture Studio, and is not a self-sufficient map editor  

**Q: How to install mtools**  
A: The installation process is described in the [README](https://github.com/ins1x/mtools/blob/master/README.md)

**Q: How do I make mtools available only for rcon?**  
A: Create an empty file rcon.txt in the _/scriptfiles/mtools_ folder  

**Q: Where can I find the Texture Studio documentation**  
A: On the [official wiki of Texture Studio](https://github.com/Crayder/Texture-Studio/wiki/Using-Texture-Studio)

**Q: Where are the saved maps stored?**  
A: As default in Texture Studio _/scriptfiles/tstudio/exportmaps_  

**Q: If mtools provides an interface on dialogs, does this mean that the standard interface is disabled?**  
A: The standard interface still works, the mtools menu call can be configured with a convenient key  

**Q: Where can I find previous versions of the streamer plugin**  
A: On official github [releases](https://github.com/samp-incognito/samp-streamer-plugin/releases)  

## Errors/Bugs/Problems

**Error: Function not registered: 'FunctionName' or [debug] Run time error 19: "File or function is not found"**
So you either have not connected the streamer plugin.  
Check server.cfg file plugins section, and plugins folder at TextureStudio main folder.  
Streamer plugin setup instructions https://github.com/samp-incognito/samp-streamer-plugin/wiki.  

**Streamer plugin: FunctionName: Expecting 8 parameter(s), but found 9.**  
Your version of the streamer plugin does not match the version of the include file.
You need to recompile it, for your current version of the streamer. 

**Q: After entering the /mtexture command and others to work with textures, the main mtools menu does not open**  
A: Press (C + KEY_WALK) and menu it will work again. (Default: KEY_WALK = ALT)  

## Texture Studio versions

Texture Studio 2.0 and 2.1 have only support Russian language, and provided without source code (unnoficial builds)  
Texture Studio 2.0 use old streamer [version 2.7.2 (TS 2.0 RU)](https://github.com/samp-incognito/samp-streamer-plugin/releases/tag/v2.7.2)  
Official Texture Studio 1.9 use new streamer [version 2.9.4 (TS 1.9 EN)](https://github.com/samp-incognito/samp-streamer-plugin/releases/tag/v2.9.4)  

- [SA:MP Texture Studio 2.1 RUS + mtools](https://drive.google.com/file/d/1y-4jfvl5EpzH5FeN2Hji62NBIB88rMkv/view?usp=sharing)
- [SA:MP Texture Studio 2.0 RUS](https://vk.com/@tip_mapper-texture-studio-20-rus)
- [SA:MP Texture Studio 1.9 (original)](https://github.com/Pottus/Texture-Studio)  
- [CR:MP Texture Studio v1.5](https://drive.google.com/file/d/1SZhzQ5jD0-ctlgXKPqj-bBrv6-J9yxki/view)