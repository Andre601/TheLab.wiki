The installing of the plugin is very simple.

After you purchased the plugin from the spigot-page, you can just put in the plugins-folder of your server.  
But don't forget to add the Link to the Ressourcepack in the server.properties file of your server.

You can get the link to the Ressourcepack by contacting Fr33stylerRO.

After setup everything and restarting the server, you will find the new created folder "TheLab" inside your plugins folder.  
This folder contains the following files:
* [[config.yml|Installing the plugin#config.yml]]
* [[database.yml|Installing the plugin#Database.yml]]
* [[experiments.yml|Installing the plugin#experiments.yml]]
* [[messages.yml|Installing the plugin#messages.yml]]

## Config.yml
The config.yml contains the main settings of the plugin.

These are the following settings:

```yaml
WaitTime: <number>
``` 
Default: `30`  
The amount in seconds, until the game will start, if the minimum amount of players is reached.

```yaml
Whitelist:
- /<allowed command>
- /<allowed command>
- ...
```
Default: `/mute` and `/list`  
A list of commands, that the player should be able to use while in the game.

```yaml
SignGlass: <true/false>
```
Default: `true`  
Spans a colored glasspane, that shows, if the game is available (green) or not (red).

```yaml
PrivateChat: <true/false>
```
Default: `true`  
Should players ingame be able to see the chat of other players, that are not in the game and vise-versa?

```yaml
AutoJoinOnEnd: <true/false>
```
Default: `true` 
If set to true, players will automaticly join the game, if it is finished.  
I recommend, set it to `false`, if you using BungeeMode.

```yaml
CommandsWin:
- <command>
- <command>
- ...
```
Default: `money give %first% 0`, `money give %second% 0`, `money give %third% 0` and `money give %other% 0`  
List of commands, that should be run from console, after the game has finished.  
You can use the placeholders `%first%`, `%second%`, `%third%` and `%other%` for the player on the first, second, third place and any other.

```yaml
BungeeMode:
  Enabled: <true/false>
  ServerOnGameEnd: <servername>
```
Default: Enabled is set to `false` and the ServerOnGameEnd is set to `Hub`  
If BungeeMode is enabled, every player, that joins the server will automaticly join the game.  
If the game ends, the player will be send to the configured Server (You need to set `AutoJoinOnEnd` to false).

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

## Database.yml  
The Database contains all saved games and the connected minigames of them.  
>ou shouldn't change anything there, unless, you're knowing, what you do!

## experiments.yml  
This file contains all available minigames, that can be used in the plugin.  
You can change, how long the game should be, what the name on the sign should be and what for a item should be displayed in the itemframe.  
Do NOT change the name the name written in caps!

## messages.yml  
This file contains all messages, that can be translated. Some of them are the messages of Dr. Zuk and the description of the minigames.  
You can add a \# to the gamedescription, to set a new line.