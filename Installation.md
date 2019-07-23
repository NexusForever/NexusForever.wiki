This guide is a quick run through on how to setup NexusForever.

**Table of Contents**
* [Prerequisites](#prerequisites)
* [Building](#building)
* [Database Files](#database-files)
* [Base Map Files](#base-map-files)
* [Game Table Files](#game-table-files)
* [Configuration File](#configuration-files)
* [Account Creation](#account-creation)
* [Launching](#launching)

### Prerequisites
* [Visual Studio 2019](https://visualstudio.microsoft.com/downloads/) with [.NET Core 2.2 ](https://dotnet.microsoft.com/download/dotnet-core/2.2)and C# 7.3
* [MySQL](https://www.mysql.com/) or [MariaDB](https://mariadb.org/) server
* WildStar 16042 client

***

### Building
The build process for NexusForever is straightforward, with the solution loaded in Visual Studio you only need to restore the NuGet packages and build the solution.  

***

### Database Files
The database layout for NexusForever revolves around 3 separate databases, authentication, character and world.  
The authentication database includes account information for all realms, the character database includes realm dependent information such as characters and guilds for a single realm and finally the world database includes static information shared by all realms such as unit spawns.  

You want to execute the 3 base SQL files found in `...\Database\Base` of your NexusForever repository directory on 3 separate databases, by default these are `nexus_forever_auth`, `nexus_forever_character` and `nexus_forever_world`.  
With the base files executed you now need to execute all the SQL files found in the `...Database\Updates` on the respective database in order by date.  

The final step is to add the world server information to the `server` table found in `nexus_forever_auth`, by default this should be:  
```
INSERT INTO `server` (`name`, `host`, `port`, `type`) VALUES ('NexusForever', '127.0.0.1', 24000, 0);
```

***

### Base Map Files
Base maps are generated files used by NexusForever that contain various bits of information about the maps in Wildstar including grid, zone and terrain height information.

The base maps can be generated using the `MapGenerator` which is included as part of the solution.  
The `MapGenerator` takes 2 launch parameters, the first being the path to your WildStar clients `patch` folder and the second being the operation flags, a flag of 2 will generate the base maps.  
**Note: Multi threaded generation is currently broken, you can force a single thread with flag 4**
```
NexusForever.MapGenerator "C:\Program Files (x86)\NCSOFT\WildStar\Patch" 6
```

Once the process completes you'll find a folder called `map` in the same folder as the `MapGenerator` executable containing many `.nfmap` files, copy this folder to your NexusForever world server build folder.

***

### Game Table Files
WildStar uses client side game tables (similar to dbc or db2 files from World of Warcraft) to supply the client with various bits of information about items, quest, spells, ect..., NexusForever utilises this information as well.  

We can use the `MapGenerator` from the previous step to extract the game tables from the client, the only difference is the operation flag, a flag of 1 will extract the game tables.
```
NexusForever.MapGenerator "C:\Program Files (x86)\NCSOFT\WildStar\Patch" 1
```

Once the process completes you'll find a folder called `tbl` in the same folder as the `MapGenerator` executable containing many `.tbl` files and one or more `.bin` localisation files depending on the amount of client languages you have installed, copy this folder to your NexusForever world server build folder.

***

### Configuration Files
In the build folders for the 3 separate servers you'll find a configuration JSON file: 
* `StsServer.example.json`
* `AuthServer.example.json`
* `WorldServer.example.json`

Copy or rename these files by removing the `.example` extension. Update the MySQL information in both these configuration files to match the 3 databases created earlier.   

With this information set correctly the STS, auth and world servers should start successfully.

***

### Account Creation
In order to login to the server you'll need to create an account, this can be achieved from the world server console.  
You can use the `account create` subcommand to achieve this, the command takes 2 parameters of a email/username and password.  
e.g. `account create NexusForever 123` would create an account with username NexusForever and password of 123.

With an account created you can now use it to login to the server from the main menu of WildStar.

***

### Launching
Copy `NexusForever.ClientConnector.exe` and `Newtonsoft.Json.dll` from your `NexusForever.ClientConnector` build folder into the `WildStar\Client64` folder (at this time the connector only supports the x64 client).

Running the connector with administration privileges will open a console window allowing you to specify what host you would like your WildStar client to connect to, for a local server you need to enter either `127.0.0.1` or `localhost`.

Your entered host will be saved to a file called `config.json`, this allows you to skip entering the host for future launches of the connector.  
If you wish to change the saved host you can either modify this file or delete it which will prompt you for a new host on the next launch.
