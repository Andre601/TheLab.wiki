This page contains all available commands and permissions in the game.

## Overview
* [[Player commands|Commands and Permissions#player commands]]
* [[Admin commands|Commands and Permissions#admin commands]]
* [[Other permissions|Commands and Permissions#other permissions]]

## Player commands
| command        | permission   | description         |
| -------------- | ------------ | ------------------- |
| /tl join \<id> | _none_       | Join a arena.       |
| /tl leave      | _none_       | Leaving the game.   |
| /tl quickjoin  | tl.quickjoin | Quickly join a game |

## Admin commands
| Command                                        | permission | description                                      |
| ---------------------------------------------- | ---------- | ------------------------------------------------ |
| /tl create \<id> \<MinPlayer>                  | tl.admin   | Creates a new game                               |
| /tl delete \<id>                               | tl.admin   | Deletes a existing game                          |
| /tl addexperiment \<id> \<experiment>          | tl.admin   | adds a experiment (minigame)                     |
| /tl delexperiment \<id> \<experiment>          | tl.admin   | Removes a experiment (minigame)                  |
| /tl reload                                     | tl.admin   | Reloads the plugin                               |
| /tl addstats \<player> \<wins/atoms> \<amount> | tl.admin   | Adds \<amount> of wins/atoms to player \<player> |
| /tl skip                                       | tl.admin   | Skips a game                                     |

## Other permissions
That are permissions, that aren't for any command.

| Permission    | Description              |
| ------------- | ------------------------ |
| tl.join.\<id> | Lets you join game \<id> |