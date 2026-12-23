# R&R Mini-Games

Клиентская сборка для лаунчера Runes & Rails. В Solguard игрок строит базу и защищает ратушу от ночных волн разбойников.

![Осада базы в Solguard](cover.png)

## Подключение к лаунчеру

Добавьте объект из [build-entry.json](https://raw.githubusercontent.com/Carpincho3/rnr-minigames/main/build-entry.json) в массив `builds` основного каталога. Для первого теста указана роль `admin`. Эта настройка управляет видимостью карточки в лаунчере. Файлы дистрибутива доступны по прямым ссылкам.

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

## Solguard 1.13

[Клиент NeoForge](https://github.com/Carpincho3/rnr-minigames/releases/download/client-1.13/Solguard-Client-NeoForge-21.1.252-1.13.jar) · [Исходники клиента с файлами сборки](https://github.com/Carpincho3/rnr-minigames/releases/download/client-1.13/Solguard-Client-1.13-source.zip) · [Контрольные суммы](SHA256SUMS)

Распакуйте архив исходников и выполните `gradlew.bat -PpaperClient jar` в Windows или `sh gradlew -PpaperClient jar` в Linux и macOS с JDK 21. Результат появится в `build/libs`. Серверный плагин Paper устанавливается отдельно.

## Авторы и лицензия

Клиент основан на [Reign of Nether 1.5.1e](https://github.com/SoLegendary/reignofnether/tree/2ab31a6b68824cac0cb1c37e2621afe541db93cb). Авторы исходного проекта — SoLegendary, Goodbird и участники Reign of Nether. Изменения Runes & Rails от 23 декабря 2026 года включают адаптацию под NeoForge, сетевой протокол для Paper, интерфейс Solguard и хаб мини-игр. Клиент распространяется по [GNU GPL v3](LICENSE.txt).
