**Добро пожаловать mtools wiki!**
![logo](https://github.com/ins1xpub/mtools/blob/master/img/logo_mtools.png)
# Описание
**MTOOLS** - это фильтрскрипт, который дополняет Texture Studio и предоставляет классический диалоговый интерфейс с основными функциями редактора карт.

**MTOOLS** появился в результате того, что мне не хватало некоторых базовых функций в Texture Studio, их список пополнялся \
и возникла идея слияния в один скрипт-фильтр. Задача mtools - предоставить мапперам больше функций для более гибкой работы.

# Установка:
* Установите последнюю версию *[Texture Studio](https://vk.com/tip_mapper?w=page-89889560_49251374)*
* Скопируйте [mtools.amx](https://github.com/ins1x/mtools/tree/master/mtools-demo) в папку filterscripts
* Создайте папку /scriptfiles/mtools
* Откройте в любом редакторе файл server.cfg и допишите в `filtescripts mtools`
>Примечание: mtools подключается после tstudio (filterscripts tstudio mtools)

```
filterscripts tstudio mtools
plugins crashdetect sscanf streamer filemanager
```
Примечание: Подключайте mtools после tstudio (`filterscripts tstudio mtools`)

### Требования
* SA:MP 0.3.7 R2 server либо выше (DL не поддерживается)
* [Incognito Streamer plugin v 2.7.2](https://github.com/samp-incognito/samp-streamer-plugin/releases/tag/v2.7.2)
* **mtools** работает с Texture Studio 2.0 и выше
> Поддержка нового стримера version 2.9.4 будет реализована позже.

# Как использовать:
* Запустите Texture Studio через samp-server.exe
* В клиенте samp добавьте сервер по адресу localhost:7777
* Подключитесь к серверу.
* После загрузки, нажмите <ALT> либо введите /mtools, чтобы открыть главное меню
* При первом запуске рекомендуется сразу перейти в раздел настроек, и настроить mtools под себя

### Доступные команды
[Полный список доступных команд](https://github.com/ins1x/mtools/wiki/Commands)
### Rcon
Чтобы сделать mtools доступным только для rcon, создайте пустой файл rcon.txt в папке _/scriptfiles/mtools_