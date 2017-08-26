TheLab has 4 different yaml-files, wich have different purposes.  
These files are:
* [[config.yml|Files#configyml]]
* [[database.yml|Files#databaseyml]]
* [[experiments.yml|Files#experimentsyml]]
* [[messages.yml|Files#messagesyml]]

## config.yml
The config.yml contains the main settings of the plugin.

These are the following settings:

```yaml
WaitTime: <number>
``` 
Default: `30`  
The amount in seconds, until the game will start, if the minimum amount of players is reached.

----
```yaml
Whitelist:
- /<allowed command>
- /<allowed command>
- ...
```
Defaults:
```
- /mute
- /list
```  
A list of commands, that the player should be able to use while in the game.

----
```yaml
SignGlass: <true/false>
```
Default: `true`  
Spaws a colored glasspane, that shows, if the game is available (green) or not (red).

-----
```yaml
PrivateChat: <true/false>
```
Default: `true`  
Should players ingame be able to see the chat of other players (false), that are not in the game and vise-versa?

----
```yaml
AutoJoinOnEnd: <true/false>
```
Default: `true`  
If set to true, players will automaticly join the game, if it is finished.  
I recommend, set it to `false`, if you using BungeeMode.

----
```yaml
DisableMobsInAreaMap: <true/false>
```  
Default: `false`  
If set to true, the plugin will prevent any Mobspawning in the world, except Mobspawning from itself.

----
```yaml
CommandsWin:
- <command>
- <command>
- ...
```
Defaults:
```
- money give %first% 0
- money give %second% 0
- money give %third% 0
- money give %other% 0
```  
List of commands, that should be run from console, after the game has finished.  
You can use the placeholders `%first%`, `%second%`, `%third%` and `%other%` for the player on the first, second, third place and any other.

----
```yaml
BungeeMode:
  Enabled: <true/false>
  ServerOnGameEnd: <servername>
  StopServerOnEnd: <true/false>
```
Defaults:
```
Enabled: false
ServerOnGameEnd: Hub
StopServerOnEnd: false
```  
If BungeeMode is enabled, every player, that joins the server will automaticly join the game.  
If the game ends, the player will be send to the configured Server (You need to set `AutoJoinOnEnd` to false).  
StopServerOnEnd will stop the server, if it is set to true.

----
```yaml
MySQL:
  Enabled: <true/false>
  QueueAmount: <number>
  Host: <IP>
  Database: <database name>
  Username: <Name>
  Password: '<password>'
  Port: <port>
```
Defaults:  
```
Enabled: false  
QueueAmount: 20  
Host: 127.0.0.1  
Database: database  
Username: Fr33styler  
Password: '12345'  
Port: 3306
```  
Here, you can setup, if the plugin should use a MySQL-connection.

## database.yml  
The Database contains all saved games and the connected minigames of them.  
you shouldn't change anything there, unless, you're knowing, what you do!

## experiments.yml  
This file contains all available minigames, that can be used in the plugin.  
You can change, how long the game should be, what the name on the sign should be and what for a item should be displayed in the itemframe.  
Do NOT change the name the name written in caps!

## messages.yml  
This file contains all messages, that can be translated. Some of them are the messages of Dr. Zuk and the description of the minigames.  
You can add a \# to the gamedescription, to set a new line.