## Game Mode Settings
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Game Mode | What game mode the next game will be | Vanilla / Classic / Draft / Hide And Seek | Classic |

-----------------------
## Draft Settings
Draft mode is a variation of Classic mode where you're given more agency with regards to your role.\
Players are assigned a hidden Player #. On your turn, you choose between one of three roles.\
Alternatively, you can choose Random, which will hide your role from everyone else.

| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Hide role selections | Hide all role selections for each player | Toggle | False |
| No Random Option | No random role option is available to select | Toggle | False |
| Turn Timer | Time in seconds each player gets to choose their role | Time | 15s |

<!--
-----------------------
## Killing Only Settings
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Neutral Roles | How many neutrals roles will spawn | Number | 1 |
| Veteran Count | How many Veterans will spawn | Number | 1 |
| Vigilante Count | How many Vigilantes will spawn | Number | 1 |
| Add Arsonist | Whether Arsonist will be added to the role list | Toggle | True |
| Add Plaguebearer | Whether Plaguebearer will be added to the role list | Toggle | True |
| Add Reaper | Whether Reaper will be added to the role list | Toggle | True |
-->
-----------------------
## Hide And Seek Settings
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Hide And Seek Lead Time | Wait Period Duration | Time | 10s |
| Hide And Seek Hide Time | Hide And Seek Timer | Time | 5m |
| Hide And Seek Final Hide Time | Hide And Seek Final Hide Time | Time | 10s |
| Hide And Seek Use Flashlight | Hide And Seek Use Flashlight | Toggle | True |
| Task Punish Time | Task Punish Time | Time | 10s |
| All Task Punish Time | All Task Punish Time | Time | 20s |
| Hunter Vision | Hunter Vision | Factor | 0.4x |
| Hunter Flashlight Size | Hunter Flashlight Size | Factor | 0.35x |
| Hunter Final Time Speed | Hunter Final Time Speed | Factor | 1.2x |
| Hunter Light Cooldown | Hunter Light Cooldown | Time | 25s |
| Hunter Light Duration | Hunter Light Duration | Time | 5s |
| Hunter Admin Cooldown | Hunter Admin Cooldown | Time | 5s |
| Hunter Admin Duration | Hunter Admin Duration | Time | 10s |
| Hunter Arrow Cooldown | Hunter Arrow Cooldown | Time | 5s |
| Hunter Arrow Duration | Hunter Arrow Duration | Time | 5s |
| Hunted Vision | Hunted Vision | Factor | 0.6x |
| Hunted Flashlight Size | Hunted Flashlight Size | Factor | 0.25x |
| Hunted Defense Options | Hunted Defense Options | Shield / Vent / Both | Shield |
| Hunted Shield Cooldown | Hunted Shield Cooldown | Time | 25 |
| Hunted Shield Duration | Hunted Shield Duration | Time | 5s |
| Hunted Shield Rewind | Hunted Shield Rewind | Time | 2s | 
| Hunted Vent Duration | Hunted Vent Duration | Time | 3s |
| Hunted Vent Charges | Hunted Vent Charges | Number | 3 |

-----------------------
## Role Settings
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Min Neutral Benign Roles | The minimum number of Neutral benign roles a game can have | Number | 1 |
| Max Neutral Benign Roles | The maximum number of Neutral benign roles a game can have | Number | 1 |
| Min Neutral Evil Roles | The minimum number of Neutral evil roles a game can have | Number | 1 |
| Max Neutral Evil Roles | The maximum number of Neutral evil roles a game can have | Number | 1 |
| Min Neutral Killing Roles | The minimum number of Neutral killing roles a game can have | Number | 1 |
| Max Neutral Killing Roles | The maximum number of Neutral killing roles a game can have | Number | 1 |

-----------------------
## Modifier Settings
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Enable Modifiers | Whether modifiers are assigned to players | Toggle | False |
| Min Modifiers | The minimum number of modifiers a game can have | Number | 1 |
| Max Modifiers | The maximum number of modifiers a game can have | Number | 1 |

-----------------------
## Custom Game Settings
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Max Emergency Meetings | Max number of emergency meetings that can be called per game | Number | 5 |
| Camouflaged Comms | Whether everyone becomes camouflaged when Comms are sabotaged | Toggle | True |
| Impostors can see the roles of their team | Whether Impostors are able to see which Impostor roles their teammates have | Toggle | True |
| Dead can see everyone's roles and Votes | Whether dead players are able to see the roles and votes of everyone else | Toggle | True |
| Parallel Medbay Scans | Whether players have to wait for others to scan | Toggle | False |
| Disable Level Icons | Whether all level icons are removed in meetings | Toggle | False |
| Disable Player Nameplates | Whether all decorative nameplates are disabled in meetings | Toggle | False |
| Disable Meeting Skip Button | Whether the meeting button is disabled | No / Emergency / Always | No |
| Hide Obstructed Player Names | Whether players can see other player names through walls | Toggle | False |
| No Cameras First Round | Whether cameras are disabled in the first round | Toggle | False |
| Tasks To Unlock Cameras | Number of tasks needed to be completed before cameras can be used | Number | 0 |
| Random Spawns | Players will spawn at random points in the map at the start of a game | No / Always / Only At Start | No |
| Ghost Speed | The speed at which dead players can travel | Factor | 1.5x |
| Game Start Cooldown | The cooldown for all roles at the start of the game (greater than 0 to enable) | Time | 10s |
| Meeting End Cooldown | The cooldown for all roles after a meeting (greater than 0 to enable) | Time | 0s |
| Dead Impostors Can't Sabotage | Whether dead impostors can't use activate sabotages | Toggle | False |
| Hide Vent Anims in Shadow | Whether players can see vents open or close when outside of vision | Toggle | False |
| Crew Killers Continue | Whether the game will continue if a crew killer is still alive | Toggle | False |
| Last 2 No Venting | Whether the final 2 players can vent | Toggle | False |

-----------------------
## Map Settings
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Random Map Enabled | Choose Random Map | Toggle | False |
| Random Map Skeld | Skeld Chance | Percentage | 0% |
| Random Map Mira | Mira Chance | Percentage | 0% |
| Random Map Polus | Polus Chance | Percentage | 0% |
| Random Map Airship | Airship Chance | Percentage | 0% |
| Random Map Fungle | Fungle Chance | Percentage | 0% |
| Random Map Submerged | Submerged Chance | Percentage | 0% |
| Random Map LevelImposter | LevelImposter Chance | Percentage | 0% |

-----------------------
## Better Polus Settings
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Vent Improvements | Better Polus Vent Layout | Toggle | True |
| Vitals Lab | Vitals Moved To Lab | Toggle | True |
| Cold Temp Death Valley | Cold Temp Moved To Death Valley | Toggle | True |
| Wifi Chart Course Swap | Reboot Wifi And Chart Course Swapped | Toggle | True |

-----------------------
## Last Game First Kill Shield Settings
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Shield First Kill | Place a shield on the player who was first killed during the last game | Toggle | True |
| Shield First Kill If Crewmate Only | Only place a shield on a crewmate | Toggle | False |
| Who Can See First Kill Shield | Who can see the shielde on the player | Everyone / Player Only / No One | Everyone |
| Shield Disappears On Attack | Shield disappears if the player attacks another | Toggle | True |

-----------------------
## Task Tracking Settings
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| See Tasks During Round | Whether people see their tasks update in game | Toggle | False |
| See Tasks During Meetings | Whether people see their task count during meetings | Toggle | True |
| See Tasks When Dead | Whether people see everyone's tasks when they're dead | Toggle | True |

-----------------------
## Assassin Ability
The Assassin Ability is given to a certain number of Impostors or Neutral Killers.\
This ability gives the Impostor or Neutral Killer a chance to kill during meetings by guessing the roles or modifiers of others.\
If they guess wrong, they die instead.

**Game Options**
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Number of Impostor Assassins | How many Impostors can Assassinate | Number | 1 |
| Number of Neutral Killing Assassins | How many Neutral Killers can Assassinate | Number | 1 |
| Amnesiac Turned Impostor Can Assassinate | Whether former Amnesiacs now Impostor can Assassinate | Toggle | True |
| Amnesiac Turned Neutral Killing Can Assassinate | Whether former Amnesiacs now Neutral Killers can Assassinate | Toggle | True |
| Traitor Can Assassinate | If someone turns into a Traitor they can Assassinate | Toggle | True |
| Sidekick Can Assassinate | If someone turns into a Sidekick they can Assassinate | Toggle | True |
| Assassin Kill | The number of kill the Assassin can do with his ability | Number | 1 |
| Assassin Multiple Kill | Whether the Assassin can kill more than once per meeting | Toggle | True |
| Assassin Guess Crewmate | Whether the Assassin can Guess "Crewmate" | Toggle | False |
| Assassin Guess Neutral Benign  | Whether the Assassin can Guess Neutral Benign roles | Toggle | True |
| Assassin Guess Neutral Evil  | Whether the Assassin can Guess Neutral Evil roles | Toggle | True |
| Assassin Guess Neutral Killing  | Whether the Assassin can Guess Neutral Killing roles | Toggle | True |
| Assassin Guess Impostors  | Whether the Assassin can Guess Impostor roles | Toggle | False |
| Assassin Guess Crewmate Modifiers  | Whether the Assassin can Guess Crewmate Modifiers | Toggle | True |
| Assassin Can Guess Lovers  | Whether the Assassin can Guess Lovers | Toggle | True |
| Assassin Can Guess After Voting  | Whether the Assassin can Guess after voting | Toggle | True |
| Assassinate Snitch via Crewmate Guess  | Whether the Assassin can kill the Snitch by Guessing Crewmate | Toggle | False |
| Show Guess Info In Ghost Chat | Assassinate Info Visible In Ghost Chat | Toggle | True 
