This page contains all available commands and permissions in the game.

## Overview
* [[Player commands|Commands and Permissions#player commands]]
* [[Admin commands|Commands and Permissions#admin commands]]
* [[Special commands|Commands and Permissions#special commands]]

## Player commands
| command       | permission | description       |
| -------       | ---------- | ----------------- |
| /tl join \<id> | _none_     | Join a arena.     |
| /tl leave     | _none_     | Leaving the game. |

## Admin commands
| Command                               | permission | description                     |
| ------------------------------------- | ---------- | ------------------------------- |
| /tl create \<id> \<MinPlayer>         | tl.admin   | Creates a new game              |
| /tl delete \<id>                      | tl.admin   | Deletes a existing game         |
| /tl addexperiment \<id> \<experiment> | tl.admin   | adds a experiment (minigame)    |
| /tl delexperiment \<id> \<experiment> | tl.admin   | Removes a experiment (minigame) |
| /tl reload                            | tl.admin   | Reloads the plugin              |

## Special commands
This commands are **only** available threw the setup-wizard!

setup-wizard explains, in wich setup this command is available:  
`experiment` - The command is only in the setup-wizard for experiments (minigames) available.  
`game` - The command is only in the setup-wizard for the game available.  
`both` - The command is in both setup-wizards available.

| Command            | permission | setup-wizard | description                                |
| ------------------ | ---------- | ------------ | ------------------------------------------ |
| /tl addspawn       | tl.admin   | experiment   | Adds a spawnpoint to the experiment        |
| /tl addsecondspawn | tl.admin   | experiment   | Adds a second spawnpoint to the experiment |
| /tl addthirdspawn  | tl.admin   | experiment   | Adds a third spawnpoint to the experiment  |
| /tl setselection   | tl.admin   | experiment   | Saves the selected area                    |
| /tl setlobby       | tl.admin   | game         | Sets the lobby of the game                 |
| /tl addlobby       | tl.admin   | game         | Adds a lobbypoint, when the game starts    |
| /tl addpath        | tl.admin   | game         | Adds a waypoint to the path of Dr. Zuk     |
| /tl setdoor        | tl.admin   | game         | Sets the door, where Dr. Zuk enters        |