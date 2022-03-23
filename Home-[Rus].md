Наш новый проект **[Mappingwiki](https://bitbucket.org/1nsanemapping/mappingwiki/wiki/Home)** :bookmark:
![logo](https://github.com/ins1xpub/mtools/blob/master/img/logo_mtools.png)
# Описание
**MTOOLS** - это filterscript, который дополняет Texture Studio и предоставляет классический диалоговый интерфейс.  
Mtools дает мапперам больше возможностей для повышения производительности.

# Установка:
### Автоматическая установка
* Скачайте готовую сборку на базе [Texture Studio 2.1 + mtools](https://drive.google.com/file/d/1_bN9u0y4VgE7pq7dgx_BI_u36dQqQxlT/view?usp=sharing)
* Распакуйте архив в удобное место и запустите samp-server.exe, подключитесь к localhost в клиенте
### Ручная установка:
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
* [SA:MP 0.3.7 R2 server](https://www.sa-mp.com/download.php) либо выше (DL не поддерживается)
* [Incognito Streamer plugin v 2.7+](https://github.com/samp-incognito/samp-streamer-plugin/releases/tag/v2.7.2)
* **mtools** работает с [Texture Studio 2.0](https://vk.com/tip_mapper?w=page-89889560_49251374) и выше

# Как использовать:
* Запустите Texture Studio через samp-server.exe
* В клиенте samp добавьте сервер по адресу localhost:7777
* Подключитесь к серверу.
* После загрузки, нажмите <ALT> либо введите /mtools, чтобы открыть главное меню
* При первом запуске рекомендуется сразу перейти в раздел настроек, и настроить mtools под себя

### Доступные команды
[Полный список доступных команд](https://github.com/ins1x/mtools/wiki/Commands)

### FAQ
[Найти ответы на большинство вопросов сможете в нашем FAQ ](https://github.com/ins1x/mtools/wiki/FAQ)

### Disclaimer
Этот скрипт не претендует на оригинальность и предоставляется "как есть". Разработчик не пытается создать еще один редактор карт, а дополнить существующий для удобства работы. mtools ориентирован в первую очередь на русскоязычное сообщество. Это демо версия, возможно вы обнаружите ошибки и недочеты, сообщите о них в группу автора
VK Homepage: https://vk.com/1nsanemapping