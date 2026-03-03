![](https://boards.aaemu.pw/assets/files/2018-10-11/1539288486-150348-aaemu-blank-text.png)

**Версия клиента:** ArcheAge 3.0.4.2 (r336598)\
**Последнее обновление руководства:** 08.02.2025

Перед началом убедитесь, что вы:

1.  Имеете 15+ ГБ свободного места
2.  Используете Windows 10/11 (64-bit)
3.  Закрыли все конфликтующие программы (Skype, VPN и т.д.)

## Содержание

1.  [Основные компоненты](#основные-компоненты)
2.  [Подготовка окружения](#подготовка-окружения)
3.  [Настройка MySQL](#настройка-mysql)
4.  [Конфигурация серверов](#конфигурация-серверов)
5.  [Запуск и проверка](#запуск-и-проверка)
6.  [Частые проблемы](#частые-проблемы)

## Основные компоненты

Ознакомьтесь со [структурой AAEmu](https://github.com/NL0bP/AAEmu/wiki/Components) перед началом установки.

## Подготовка окружения

### Необходимые компоненты

1.  **MySQL Server 8.0.32**\
    [Скачать установщик](https://downloads.mysql.com/archives/get/p/25/file/mysql-installer-community-8.0.32.0.msi)\
    *Выберите компоненты:*
    *   MySQL Server
    *   MySQL Workbench
    *   Connector/NET

2.  **.NET 8 SDK**\
    [Официальный сайт](https://dotnet.microsoft.com/ru-ru/download/dotnet/8.0)\
    *Требуется версия не ниже 8.0.100*

3.  **Репозиторий AAEmu**
    ```bash
    git clone -b client_version/3.0_client_(2017_04_20)+ https://github.com/NL0bP/AAEmu.git
    ```
    Или [скачать ZIP](https://github.com/NL0bP/AAEmu/archive/refs/heads/client_version/3.0_client_\(2017_04_20\)+.zip)

4.  **Архивные базы данных**\
    Получите через [Discord AAEmu](https://discord.gg/aaemu):

    *   compact.sqlite3 (клиентская база)
    *   compact.server.table.sqlite3 (серверная база)

    *Поместите в: `AAEmu.Game/Data`*

5.  **Клиент ArcheAge**\
    [Торрент-файл](https://cdn.discordapp.com/attachments/1110931096197136494/1270825274853953638/ArcheAge_3_0_4.7z.torrent)

6.  **Лаунчер**\
    [Последняя версия](https://github.com/ZeromusXYZ/AAEmu-Launcher/releases/latest)

## Настройка MySQL

1.  Создайте схемы:
    ```sql
    CREATE SCHEMA `aaemu_login` DEFAULT CHARACTER SET utf8mb4;
    CREATE SCHEMA `aaemu_game_3042` DEFAULT CHARACTER SET utf8mb4;
    ```

2.  Импортируйте структуры:
    ```sql
    -- Для aaemu_login:
    USE aaemu_login;
    SOURCE AAEmu/SQL/aaemu_login.sql;

    -- Для aaemu_game_3042:
    USE aaemu_game_3042;
    SOURCE AAEmu/SQL/aaemu_game.sql;
    ```

3.  Добавьте тестовые данные:
    ```sql
    USE aaemu_login;
    INSERT INTO game_servers VALUES (1, 'My Server', '127.0.0.1', 1239, 0);
    INSERT INTO users VALUES (NULL, 'test', SHA2('test', 256), 'test@aaemu', NOW(), '127.0.0.1', NOW(), NOW());
    ```

## Конфигурация серверов

### Game Server (AAEmu.Game)

1.  Отредактируйте `Config.json`:
    ```json
    {
      "Connections": {
        "MySQLProvider": {
          "Host": "localhost",
          "User": "root",
          "Password": "ваш_пароль",
          "Database": "aaemu_game_3042"
        }
      },
      "ClientData": {
        "Sources": [
          "C:/ArcheAge/client/game_pak"
        ]
      }
    }
    ```

2.  Проверка путей:
    ```powershell
    .\AAEmu.Game.exe --check-data
    ```

### Login Server (AAEmu.Login)

В `config.json` укажите:

```json
{
  "Network": {
    "Port": 1237
  },
  "Connections": {
    "MySQLProvider": {
      "Database": "aaemu_login"
    }
  }
}
```

## Запуск и проверка

1.  Порядок запуска:
    ```bat
    Scripts\StartLoginServer.bat
    Scripts\StartGameServer.bat
    ```

2.  Проверьте логи:
    *   `logs/AAEmu.Login.log` — нет ошибок подключения к БД
    *   `logs/AAEmu.Game.log` — сообщение "World: 1 started"

3.  Настройка лаунчера:
    *   Путь к клиенту: `bin32/archeage.exe`
    *   Адрес сервера: `127.0.0.1:1237`
    *   Логин/пароль: test/test

## Частые проблемы

1.  **Ошибка подключения к MySQL**\
    Проверьте:
    *   Сервис MySQL запущен
    *   Пользователь имеет права доступа
    *   Порт 3306 не заблокирован брандмауэром

2.  **Клиент не видит сервер**\
    Отредактируйте `system.cfg` в папке клиента:
        cl_serveraddr = 127.0.0.1
        cl_serverport = 1239

3.  **Некорректные пути к game\_pak**\
    Используйте полные пути в формате:
    ```json
    "Sources": ["C:/ArcheAge/client/game_pak"]
    ```

4.  **Ошибки при сборке**\
    Убедитесь, что:
    *   Установлен .NET 8 SDK
    *   Нет кириллических символов в путях
    *   Запущены предварительные скрипты `restore-packages.ps1`

***

Для дополнительной помощи посетите наш [Discord-сервер](https://discord.gg/aaemu) или [Wiki](https://github.com/NL0bP/AAEmu/wiki).

**Удачной игры!** 🎮
