Вот детализированная версия руководства с пошаговыми уточнениями:

***

# Полное руководство по установке AAEmu 3.0.4.2

**Версия:** 3.0.4.2 (r336598) | **Дата актуализации:** 08.02.2025\
![](https://boards.aaemu.pw/assets/files/2018-10-11/1539288486-150348-aaemu-blank-text.png)

***

## 🔍 Предварительные требования

1.  **ОС:** Windows 10/11 x64 (сборки 19045+)
2.  **Место на диске:**
    *   Клиент ArcheAge: 25 ГБ
    *   Серверные компоненты: 5 ГБ
3.  **Порты:**
    *   3306 (MySQL)
    *   1239 (Game Server)
    *   1237 (Login Server)
4.  **Учётные записи:**
    *   Права администратора на ПК
    *   MySQL-пользователь с полными правами

***

## 🛠️ Шаг 1: Установка базового ПО

### 1.1 MySQL Server 8.0.32

1.  Скачайте [официальный установщик](https://downloads.mysql.com/archives/get/p/25/file/mysql-installer-community-8.0.32.0.msi)
2.  Выберите компоненты:\
    ![MySQL Components](https://i.imgur.com/5XJz7lP.png)
    *   **MySQL Server**
    *   **MySQL Workbench**
    *   **Connector/NET 8.0**
3.  В процессе установки:
    *   Authentication Method: `Use Legacy Authentication Method`
    *   Установите root-пароль (запомните его!)
    *   Создайте пользователя:
        ```sql
        CREATE USER 'aaemu'@'localhost' IDENTIFIED BY 'your_strong_password';
        GRANT ALL PRIVILEGES ON *.* TO 'aaemu'@'localhost' WITH GRANT OPTION;
        ```

### 1.2 .NET 8 SDK

1.  Установите [x64 Runtime и SDK](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)
2.  Проверка в CMD:
    ```powershell
    dotnet --list-sdks
    # Должно отображаться: 8.0.100 или выше
    ```

***

## 📦 Шаг 2: Подготовка данных

### 2.1 Репозиторий AAEmu

```powershell
git clone -b client_version/3.0_client_(2017_04_20)+ https://github.com/NL0bP/AAEmu.git
cd AAEmu
git submodule update --init --recursive
```

### 2.2 Базы SQLite

1.  Получите через [Discord AAEmu](https://discord.gg/aaemu):
    *   `compact.sqlite3` (клиентская БД)
    *   `compact.server.table.sqlite3` (серверная БД)
2.  Проверьте контрольные суммы:
        compact.sqlite3          MD5: 7A2E4D1F3B... (укажите актуальные)
        compact.server.table.sqlite3 SHA-256: 9F8A5B2C7D...
3.  Поместите файлы в:\
    `AAEmu\AAEmu.Game\Data\`

***

## 🗄️ Шаг 3: Настройка MySQL

### 3.1 Создание схем

1.  Откройте MySQL Workbench
2.  Выполните последовательно:
    ```sql
    -- Для авторизации
    CREATE SCHEMA `aaemu_login` 
    DEFAULT CHARACTER SET utf8mb4 
    COLLATE utf8mb4_0900_ai_ci;

    -- Для игровых данных
    CREATE SCHEMA `aaemu_game_3042` 
    DEFAULT CHARACTER SET utf8mb4 
    COLLATE utf8mb4_0900_ai_ci;
    ```

### 3.2 Импорт структур

1.  Для `aaemu_login`:
    ```sql
    USE aaemu_login;
    SOURCE AAEmu/SQL/aaemu_login.sql;
    ```
2.  Для `aaemu_game_3042`:
    ```sql
    USE aaemu_game_3042;
    SOURCE AAEmu/SQL/aaemu_game.sql;
    ```

### 3.3 Тестовые данные

```sql
USE aaemu_login;

-- Добавление сервера
INSERT INTO game_servers (id, name, host, port, hidden) 
VALUES (1, 'LocalServer', '127.0.0.1', 1239, 0);

-- Создание тестового аккаунта
INSERT INTO users (username, password, email) 
VALUES (
  'test', 
  SHA2('test', 256), 
  'test@aaemu.local'
);
```

***

## ⚙️ Шаг 4: Конфигурация серверов

### 4.1 Game Server

1.  Отредактируйте `AAEmu.Game\bin\Debug\net8.0\Config.json`:
    ```json
    {
      "Connections": {
        "MySQLProvider": {
          "Host": "localhost",
          "Port": "3306",
          "User": "aaemu",
          "Password": "your_strong_password",
          "Database": "aaemu_game_3042"
        }
      },
      "ClientData": {
        "Sources": [
          "C:/ArcheAge/client/game_pak",
          "D:/AAEmu/ClientData"
        ]
      }
    }
    ```
2.  Проверка конфигурации:
    ```powershell
    cd AAEmu.Game\bin\Debug\net8.0
    .\AAEmu.Game.exe --check-config
    ```

### 4.2 Login Server

1.  В `AAEmu.Login\bin\Debug\net8.0\config.json`:
    ```json
    {
      "Network": {
        "Host": "0.0.0.0",
        "Port": 1237
      },
      "Connections": {
        "MySQLProvider": {
          "Host": "localhost",
          "User": "aaemu",
          "Password": "your_strong_password",
          "Database": "aaemu_login"
        }
      }
    }
    ```

***

## 🚀 Шаг 5: Запуск системы

### 5.1 Порядок запуска

1.  **Login Server**:
    ```powershell
    cd AAEmu.Login\bin\Debug\net8.0
    .\AAEmu.Login.exe
    ```
    *Ожидаемый вывод:*\
    `[INFO] LoginServer listening on 0.0.0.0:1237`

2.  **Game Server**:
    ```powershell
    cd AAEmu.Game\bin\Debug\net8.0
    .\AAEmu.Game.exe
    ```
    *Проверьте:*\
    `[INFO] World: 1 started in 00:00:12.345`

### 5.2 Настройка клиента

1.  В файле `ArcheAge\system.cfg`:
        cl_serveraddr = 127.0.0.1
        cl_serverport = 1239
        cl_use_test_servers = 1
2.  В лаунчере:\
    ![Launcher Config](https://i.imgur.com/9GgT7kL.png)
    *   Path: `...\ArcheAge\bin32\archeage.exe`
    *   Login: `test`
    *   Password: `test`

***

## 🔧 Частые проблемы и решения

### Проблема 1: "Could not connect to MySQL"

*   **Решение:**
    1.  Проверьте статус службы `MySQL80`
    2.  В Workbench выполните:
        ```sql
        SELECT user, host FROM mysql.user;
        ```
    3.  Обновите привилегии:
        ```sql
        FLUSH PRIVILEGES;
        ```

### Проблема 2: "Missing game\_pak data"

*   **Диагностика:**
    ```powershell
    .\AAEmu.Game.exe --validate-data
    ```
*   **Решение:**\
    Убедитесь, что путь в `ClientData.json` указан в формате:
    ```json
    "Sources": ["C:/ArcheAge/client/game_pak"]
    ```

### Проблема 3: "Version mismatch"

*   **Причина:** Несоответствие версий клиента и сервера
*   **Исправление:**\
    Скачайте [3.0.4.2 патч](https://mega.nz/file/example) и установите поверх клиента

***

## 📚 Дополнительные ресурсы

1.  [Официальная Wiki](https://github.com/NL0bP/AAEmu/wiki)
2.  [База знаний сообщества](https://aaemu.pw/knowledgebase)
3.  [Дискорд-сервер поддержки](https://discord.gg/aaemu)

***

**Готово!** Теперь вы можете войти в игру и начать тестирование. Для кастомизации сервера используйте [админ-панель](https://github.com/AAEmu/AdminPanel).
