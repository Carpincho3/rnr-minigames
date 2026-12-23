# R&R Mini-Games

Клиентская сборка для лаунчера Runes & Rails. В Solguard игрок строит базу и защищает ратушу от ночных волн разбойников.

> Черновик интеграции. Релиз клиента 1.13 пока не опубликован.

![Осада базы в Solguard](cover.png)

## Подключение к лаунчеру

Добавьте объект из [build-entry.json](https://raw.githubusercontent.com/Carpincho3/rnr-minigames/main/build-entry.json) в массив `builds` основного каталога. Для первого теста указана роль `admin`. Эта настройка управляет видимостью карточки в лаунчере. Карточка подготовлена для теста. Для работы прямых ссылок требуются публикация релиза и доступ к файлам.

| Параметр | Значение |
|---|---|
| ID сборки | `rnr_minigames` |
| Minecraft | Java Edition 1.21.1 |
| NeoForge | 21.1.252 |
| Java | 21 |
| Обязательные моды | [mods_list.json](https://raw.githubusercontent.com/Carpincho3/rnr-minigames/main/mods_list.json) |
| Дополнительные моды | [optional_mods.json](https://raw.githubusercontent.com/Carpincho3/rnr-minigames/main/optional_mods.json) |
| Конфигурация | [config_list.json](https://raw.githubusercontent.com/Carpincho3/rnr-minigames/main/config_list.json) |
| Обложка | [cover.png](https://raw.githubusercontent.com/Carpincho3/rnr-minigames/main/cover.png) |

Выделите сборке собственную папку игры. Адрес хаба и счётчик онлайна привязываются к ID сборки в лаунчере. Для входа сразу после запуска можно передать аргумент Minecraft `--quickPlayMultiplayer <адрес:порт>`. Используйте штатную авторизацию R&R.

Перед открытием карточки игрокам проверьте установку с нуля, подключение к хабу и возврат в Steel Sky с сохранением модов и настроек обеих сборок.

