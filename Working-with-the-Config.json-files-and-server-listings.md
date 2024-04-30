# Default settings

The default settings included in the ``ExampleConfig.json`` files should be good for most instances of testing locally and within a LAN environment.
For the login server this is [AAEmu.Login/ExampleConfig.json](https://github.com/AAEmu/AAEmu/blob/develop/AAEmu.Login/ExampleConfig.json) and for the game server this would be [AAEmu.Game/ExampleConfig.json](https://github.com/AAEmu/AAEmu/blob/develop/AAEmu.Game/ExampleConfig.json).

## Login server ``Config.json``

As of writing, below is the current example for the login server with added comments of what each line does

```JSON
{
  "SecretKey": "test",       // Private key used between login and game server
  "AutoAccount": true,       // If true, the server will automatically create new accounts if the used username does not exist yet. Set to false, if you want to make your own account creation API
  "InternalNetwork": {       // This block has settings related to communication between login and game server
    "Host": "*",             // IP address the server listens on where game server can try to connect to, can use * as wildcard, use exact IP for increased security
    "Port": 1234             // Port the game server can connect to (Private, Game Server)
  },
  "Network": {               // This block has settings related to the game client login
    "Host": "*",             // IP address the server listens on where the launcher and client will try to connect to, can use * as wildcard
    "Port": 1237,            // Port the launcher and client need to use to login (Public, Client & Launcher)
    "NumConnections": 10
  },
  "Connections": {        
    "MySQLProvider": {       // This block contains the information on how the login server can connect to the MySQL server
      "Host": "%db_host%",
      "Port": "%db_port%",
      "User": "%db_user%",
      "Password": "%db_password%",
      "Database": "aaemu_login"
    }
  }
}
```

## Game server ``Config.json``

As of writing, below is the current example for the game server with added comments of what each line does

```JSON
{
    "Id": 1,                    // Server instance ID
    "AdditionalesId": [],       // Different connector instance IDs for login server map (aka test server alias), normally not used
    "SecretKey": "test",        // Private key used between login and game server
    "Network": {                // This block contains setting related to the game client and normal gameplay data
        "Host": "*",            // IP address the server listens on where the game client will try to connect to as defined in the server listing, can use * as wildcard
        "Port": 1239,           // Port the game client must connect to as defined in the server listing
        "NumConnections": 10
    },
    "StreamNetwork": {          // This block contains setting related to the game client and streaming gameplay data
        "Host": "*",            // IP address the server listens on where the game client will connect to as defined in the server listing, can use * as wildcard
        "Port": 1250            // Port the game client must connect to. Cannot be changed, must be 1250
    },
    "WebApiNetwork": {          // If this block exists, defines where the game server's Web API is hosted on
        "Host": "*",            // IP Address the Web API listens on, can use * as a wildcard
        "Port": 1280            // Port the Web API listens on
    },
    "LoginNetwork": {           // This block contains settings on how to connect with the login server
        "Host": "%login_host%", // IP Address the login server is running on
        "Port": "%login_port%"  // Port the login server is accepting internal connections on, 1234 by default
    },
    "Connections": {
        "MySQLProvider": {      // This block contains the information on how the game server can connect to the MySQL server
            "Host": "%db_host%",
            "Port": "%db_port%",
            "User": "%db_user%",
            "Password": "%db_password%",
            "Database": "aaemu_game"
        }
    },
    "CharacterNameRegex": "^[a-zA-Z0-9а-яА-Я]{1,18}$",  // Regex expression used to validate new character names
    "MaxConcurencyThreadPool": 8,                       // Number of thread pools used by the game server
    "HeightMapsEnable": true                            // When true loads heightmap data from the client game_pak, can be set to false if there is no testing done on skills or AI to speed up server boot. Recommended to always be on
}
```

## The ``aaemu_login.game_servers`` table in MySQL

![image](https://github.com/AAEmu/AAEmu/assets/8280756/31a4373c-30bf-44fb-85bd-0dd08b979ae9)
The table has the following fields
- **ID**, this is the game server ID as defined in it's ``config.json`` file
- **Name**, the name displayed in the game client's server listing
- **Host**, IP address or host name of the game server. If not a IP address, the login server will try to resolve it to a IP and send that to the game clients that are connecting
- **Port**, port that the game client needs to use to connect to the game server
- **Hidden**, is this server hidden from the list
