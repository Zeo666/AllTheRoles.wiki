# Crewmate Roles
## Detective
### **Team: Crewmates**
The Detective is a Crewmate that can examine the chalk outlines of the recently dead.\
Once examined the Detective can then inspect players to find victims killer. \
Killers flash red, but the innocent flash green.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Detective | The percentage probability of the Detective appearing | Percentage | 0% |
| Examine Cooldown | The cooldown of the Detective's Examine ability | Time | 10s |
| Inspect Chalk Outline Casting Duration | The time that you need to stay next to the chalk outline in order to examine it | Time | 1s |
| Show Detective Reports | Whether the Detective should get information when reporting a body | Toggle | True |
| Time Where Detective Reports Will Have Role | If a body has been dead for shorter than this amount, the Detective's report will contain the killer's role | Time | 15s |
| Time Where Detective Reports Will Have Faction | If a body has been dead for shorter than this amount, the Detective's report will contain the killer's faction | Time | 30s |

-----------------------
## Haunter
### **Team: Crewmates**
The Haunter is a dead Crewmate that can reveal Impostors if they finish all their tasks.\
Upon finishing all of their tasks, Impostors are revealed to alive crewmates after a meeting is called.\
However, if the Haunter is clicked they lose their ability to reveal Impostors and are once again a normal ghost.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Haunter | The percentage probability of the Haunter appearing | Percentage | 0% |
| When Haunter Can Be Clicked | The amount of tasks remaining when the Haunter Can Be Clicked | Number | 5 |
| Haunter Alert | The amount of tasks remaining when the Impostors are alreted that the Haunter is nearly finished | Number | 1 |
| Haunter Reveals Neutral Roles | Whether the Haunter also Reveals Neutral Roles | Toggle | False |
| Who Can Click Haunter | Whether even other Crewmates can click the Haunter | All / Non-Crew / Imps Only | All |

-----------------------
## Investigator
### **Team: Crewmates**
The Investigator is a Crewmate that can see the footprints of players.\
Every footprint disappears after a set amount of time.\
The Investigator can view the security cameras from anywhere on the map.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Investigator | The percentage probability of the Investigator appearing | Percentage | 0% |
| Footprint Size | The size of the footprint | Number | 1 |
| Footprint Interval | The time interval between footprints | Time | 0.25s |
| Footprint Duration | The amount of time that the footprint stays on the ground for | Time | 10s |
| Anonymous Footprint | When enabled, all footprints are grey instead of the player's colors | Toggle | False |
| Footprint Vent Visible | Whether footprints near vents are shown | Toggle | False |
| Camera Charges | The number of times the Investigator can view cameras | Number | 4 |
| Camera Duration | The duration of one camera charge | Time | 10s |

-----------------------
## Mystic
### **Team: Crewmates**
The Mystic is a Crewmate that gets an alert revealing when someone has died.\
On top of this, the Mystic briefly gets an arrow pointing in the direction of the body.\
They Mystic can also see what other players are doing from their POV with the Mind Vision ability.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Mystic | The percentage probability of the Mystic appearing | Percentage | 0% |
| Mind Vision Cooldown | The cooldown of the Mystic's Mind Vision ability | Time | 25s |
| Mind Vision Duration | The duration of the Mystic's Mind Vision ability | Time | 10s |
| Arrow Duration | The duration of the arrows pointing to the bodies | Time | 1s |

-----------------------
## Priest
### **Team: Crewmates**
The Priest is a Crewmate that can reveal the alliance of other players.\
Based on settings, the Priest can find out whether a role is Good or Evil.\
A player's name will change color to their team.\
The Priest also has the Sancitfy ability which creates an area where no interacting can occur.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Priest | The percentage probability of the Priest appearing | Percentage | 0% |
| Confess Cooldown | The Cooldown of the Priests's Confess button | Time | 25s |
| Crewmate Killing show up as Evil | Crewmate Killing roles show up as Red | Toggle | False |
| Neutral Benign show up as Evil | Neutral Benign roles show up as Red | Toggle | False |
| Neutral Evil show up as Evil | Neutral Evil roles show up as Red | Toggle | False |
| Neutral Killing show up as Evil | Neutral Killing roles show up as Red | Toggle | False |
| Traitor does not swap Colours | The Traitor remains their original colour | Toggle | False |
| Sancitfy Cooldown | The cooldown of the Priests sanctify ability | Time | 25s |
| Sancitfy Charges | The number of times you can sanctify the ground | Number | 5 |
| Sancitfy Radius | The size of the Sanctify | Factor | 1x |

-----------------------
## Snitch
### **Team: Crewmates**
The Snitch is a Crewmate that can get arrows pointing towards the Impostors, once all their tasks are finished.\
The names of the Impostors will also show up as red on their screen.\
Based on game settings, the Snitch may not know who they are until they have one task left.\
However, when they only have a single task left, the Impostors get an arrow pointing towards the Snitch.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Snitch | The percentage probability of the Snitch appearing | Percentage | 0% |
| Snitch Sees Neutral Roles | Whether the Snitch also Reveals Neutral Roles | Toggle | False |
| Tasks Remaining When Revealed | The number of tasks remaining when the Snitch is revealed to Impostors | Number | 1 |
| Snitch Sees Impostors in Meetings | Whether the Snitch sees the Impostor's names red in Meetings | Toggle | True |
| Snitch Sees Traitor | Whether the Snitch sees the Traitor | Toggle | True |

-----------------------
## Spy
### **Team: Crewmates**
The Spy is a Crewmate that gains more information when on Admin Table and can open the admin table from anywhere on the map.\
On Admin Table, the Spy can see the colors of every person on the map.\
The Spy can also vent, and has a lighter ability that temporarily increases their vision.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Spy | The percentage probability of the Spy appearing | Percentage | 0% |
| Spy Vent | Spy Can Vent | Toggle | True |
| Admin Table Charges | The number of times the Spy can view the admin table | Number | 5 |
| Admin Table Duration | The duration of one admin table charge | Time | 10s |
| Lighter Cooldown | The vooldown of the Spy's lighter ability | Time | 30s |
| Lighter Duration | The duration of the Spy's lighter ability | Time | 15s |

-----------------------
## Trapper
### **Team: Crewmates**
The Trapper is a Crewmate that can place traps around the map.\
When players enter a trap they trigger the trap.\
In the following meeting, all players who triggered a trap will have their role displayed to the trapper.\
However, this is done so in a random order, not stating who entered the trap, nor what role a specific player is.\
The Trapper can also place traps on vents which roots the player who triggered it in place and alerts the Trapper.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Trapper | The percentage probability of the Trapper appearing | Percentage | 0% |
| Trap Cooldown | The cooldown on the Trapper's trap ability | Time | 25s |
| Maximum Number of Traps Per Game | The number of traps they can place in a game | Number | 5 |
| Trap Size | The size of each trap | Factor | 1x |
| Minimum Number of Roles required to Trigger Trap | The number of players that must enter the trap for it to be triggered | Number | 3 |
| Min Amount of Time in Trap to Register | How long a player must stay in the trap for it to trigger | Time | 1s |
| Traps Removed Each Round | Whether the Trapper's traps are removed after each meeting | Toggle | True |
| Vent Trap Cooldown | The cooldown on the Trapper's vent trap ability | Time | 25s |
| Maximum Number of Vent Traps Per Game | The number of vent traps they can place in a game | Number | 5 |
| Vent Trap Root Duration | The length of time a player caught will be rooted in place | Time | 3s |

-----------------------
## Sheriff
### **Team: Crewmates**
The Sheriff is a Crewmate that has the ability to eliminate the Impostors using their kill button.\
However, if they kill a Crewmate or a Neutral player they can't kill, they instead die themselves.\
During meetings, the Sheriff can choose to kill someone by guessing their role, however, if they guess incorrectly, they die instead.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Sheriff | The percentage probability of the Sheriff appearing | Percentage | 0% |
| Misfire Kills Crewmate | Whether the other player is killed if the Sheriff Misfires | Toggle | False |
| Can Kill Neutral | Whether the Sheriff is able to kill any Neutral bad guy | Toggle | False |
| Kill Cooldown | The cooldown on the Sheriff's kill button | Time | 25s |
| Can report who they've killed | Whether the Sheriff is able to report their own kills | Toggle | True |
| Meeting Kills | The number of kills the Sheriff can do with his ability | Number | 1 |
| Multiple Kill  | Whether the Sheriff can kill more than once per meeting | Toggle | False |
| Can Guess Neutral Benign  | Whether the Sheriff can Guess Neutral Benign roles | Toggle | False |
| Can Guess Neutral Evil  | Whether the Sheriff can Guess Neutral Evil roles | Toggle | False |
| Can Guess Neutral Killing  | Whether the Sheriff can Guess Neutral Killing roles | Toggle | False |
| Can Guess Lovers  | Whether the Sheriff can Guess Lovers | Toggle | False |
| Can Guess After Voting  | Whether the Sheriff can Guess after they have voted | Toggle | False |
| No First Round Kill | Whether the Sheriff can't use their kill ability in the first round | Toggle | False |

-----------------------
## Deputy
### **Team: Crewmates**
The Deputy has the ability to handcuff a player.\
Handcuffs will be hidden until the handcuffed player try to use a disabled button/hotkey.\
Handcuffs disable:
- Kill
- Abilities
- Vent
- Report\
\
**NOTE:**
- Duration starts after the handcuffs become visible.
- Deputy can not be in game without Sheriff.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Deputy | The percentage probability of the Deputy appearing | Percentage | 0% |
| Sheriff And Deputy Know Each Other | Sheriff And Deputy Know Each Other | Toggle | True |
| Handcuff Cooldown | Handcuff Cooldown | Time | 30s |
| Handcuff Duration | Handcuff Duration | Time | 15s |
| Gets Promoted To Sheriff | Deputy Gets Promoted To Sheriff | Off / On (Immediately) / On (After Meeting) | Off |
| Keeps Handcuffs When Promoted | Deputy Keeps Handcuffs When Promoted | Toggle | False |

-----------------------
## Veteran
### **Team: Crewmates**
The Veteran is a Crewmate that can go on alert.\
When the Veteran is on alert, anyone, whether crew, neutral or impostor, if they interact with the Veteran, they die.\
The veteran can also vent and if attacked while in a vent the perpetrator is killed instead.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Veteran | The percentage probability of the Veteran appearing | Percentage | 0% |
| Can Be Killed On Alert | Whether the Veteran dies when someone tries to kill them when they're on alert | Toggle | False |
| Alert Cooldown | The cooldown on the Veteran's alert button. | Time | 5s |
| Alert Duration | The duration of the alert | Time | 25s |
| Maximum Number of Alerts | The number of times the Veteran can alert throughout the game | Number | 3 |
| Can Vent | Whether the Veteran can vent | Toggle | False |

-----------------------
## Vigilante
### **Team: Crewmates**
The Vigilante is a Crewmate that has only one shot available to them.\
They can also track other players by tracking them during a round.\
Once they track someone, an arrow is continuously pointing to them, which updates in set intervals.\
If the Vigilante is voted off they actually survive and spawn in a random vent with an extra shot.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Vigilante | The percentage probability of the Vigilante appearing | Percentage | 0% |
| Kill Cooldown | The cooldown on the Vigilante's kill button | Time | 25s |
| Arrow Update Interval | The time it takes for the arrow to update to the new location of the tracked player | Time | 5s |
| Track Cooldown | The cooldown on the Tracker's track button | Time | 25s |
| Tracker Arrows Reset Each Round | Whether Tracker Arrows are removed after each meeting | Toggle | False |
| Maximum Number of Tracks Per Round | The number of new people they can track each round | Number | 3 |

-----------------------
## Altruist
### **Team: Crewmates**
The Altruist is a Crewmate that is capable of reviving dead players.\
Upon finding a dead body, the Altruist can hit their revive button, risking sacrificing themselves for the revival of another player.\
If enabled, the dead body disappears, so only they Altruist's body remains at the scene.\
After a set period of time, the player will be resurrected, if the revival isn't interrupted.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Altruist | The percentage probability of the Altruist appearing | Percentage | 0% |
| Revive Duration | The time it takes for the Altruist to revive a dead body | Time | 10s |
| Target's body disappears on beginning of revive | Whether the dead body of the player the Altruist is reviving disappears upon revival | Toggle | False |
| Revive Charges | The number of times you can revive players before you die | Number | 3 |

-----------------------
## Medic
### **Team: Crewmates**
The Medic is a Crewmate that can give any player a shield that will make them immortal until the Medic dies.\
A Shielded player cannot be Shifted into, Hacked or Killed by anyone, unless by suicide.\
The Medic can view vitals from anywhere on the map.\
If the Medic reports a dead body, they can get a report containing clues to the Killer's identity.\
A report can contain the name of the killer or the color type (Darker/Lighter)

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Medic | The percentage probability of the Medic appearing | Percentage | 0% |
| Show Shielded Player | Who should be able to see who is Shielded | Self / Medic / Self + Medic / Everyone | Self |
| Who Gets Murder Attempt Indicator | Who will receive an indicator when someone tries to Kill them | Medic / Shielded / Everyone / Nobody | Medic |
| ShowShieldActivated | Shield Will Be Activated | Instantly / Instantly, Visible After Meeting / After Meeting | Instantly |
| Shield breaks on murder attempt | Whether the Shield breaks when someone attempts to Kill them | Toggle | False |
| Shield Resets After Meeting | Shield Resets After Meeting | Toggle | False |
| Show Medic Reports | Whether the Medic should get information when reporting a body | Toggle | True |
| Time Where Medic Will Have Name | If a body has been dead for shorter than this amount, the Medic's report will contain the killer's name | Time | 0s |
| Time Where Medic Will Have Color Type | If a body has been dead for shorter than this amount, the Medic's report will have the type of color | Time | 15s |
| Max Vitals Charges | Number of charges you can view the vitals panel | Number | 5 |
| Vitals Duration | How long a single charge lasts for | Time | 10s |

-----------------------
## Engineer
### **Team: Crewmates**
The Engineer is a Crewmate that can fix sabotages from anywhere on the map.\
They can use vents to get across the map easily, and can seal them up too so noone else can enter or exit them.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Engineer | The percentage probability of the Engineer appearing | Percentage | 0% |
| Engineer Fix Limit | Number of times a fix can be used per round or game | Number | 1 |
| Engineer Fix Per | Whether the Engineer can fix 1 sabotage per round or per game | Round / Game | Round |
| Seal Vent Cooldown | The cooldown of the Engineer's Seal Vent button | Time | 10s |
| Seal Vent Charges | Number of charges you can seal vents | Number | 5 |
| Seal Vents Next Round | Whether the vents are sealed immediately or after the next meeting | Toggle | False |

-----------------------
## Mayor
### **Team: Crewmates**
The Mayor is a Crewmate that can vote multiple times.\
The Mayor has a Vote Bank, which is the number of times they can vote.\
They have the option to abstain their vote during a meeting, adding that vote to the Vote Bank.\
As long as not everyone has voted, the Mayor can use as many votes from their Vote Bank as they please.\
Regardless of if everyone has voted or not the Mayor can dump all their votes on a target in one click.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Mayor | The percentage probability of the Mayor appearing | Percentage | 0% |
| Initial Mayor Vote Bank | The number of votes in the Vote Bank at the start of a game | Number | 1 |
| Votes Show Anonymous | Whether the Mayor's extra votes will show up anonymously | Toggle | False |

-----------------------
## Medium
### **Team: Crewmates**
The Medium is a Crewmate that can see ghosts.\
During each round the Medium has an ability called Mediate.\
If the Medium uses this ability and no one is dead, nothing will happen.\
However, if someone is dead, the Medium and the dead player will be able to see each other and communicate from beyond the grave!\
After a meeting the Medium can view the souls of the dead and can ask them for more information.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Medium | The percentage probability of the Medium appearing | Percentage | 0% |
| Mediate Cooldown | The cooldown of the Medium's Mediate button | Time | 10s |
| Reveal Appearance of Mediate Target | Whether the Ghosts will show as themselves, or camouflaged | Toggle | True |
| Reveal the Medium to the Mediate Target | Whether the ghosts can see that the Medium is the Medium | Toggle | True |
| Who is Revealed | Which players are revealed to the Medium | Oldest Dead / Newest Dead / All Dead | Oldest Dead |
| Mediate Soul Casting Duration | The time that you need to stay next to a soul in order to get info from it | Time | 1s |

-----------------------
## Time Lord
### **Team: Crewmates**
The Time Lord is a Crewmate that can rewind time and reverse the positions of all players.\
If enabled, any players killed during this time will be revived.\
Nothing but movements and kills are affected.\
The Time Lord also has a Time Shield that they can use to protect themselves and the attacker will get rewinded by themselves.\
If enabled, the Time Lord can't use Vitals to make things more balanced.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Time Lord | The percentage probability of the Time Lord appearing | Percentage | 0% |
| Revive During Rewind | Whether the Time Lord revives dead players when rewinding | Toggle | False |
| Rewind Duration | How far the rewind goes back in time | Time | 2s |
| Rewind Cooldown | The cooldown of the Time Lord's Rewind button | Time | 25s |
| Max Uses | The amount of times the Rewind ability can be used | Number | 5 |
| Can use Vitals | Whether the Time Lord has the ability to use Vitals | Toggle | False |
| Time Shield Cooldown | Time Shield Cooldown | Time | 25s |
| Time Shield Duration | Time Shield Duration | Time | 5s |

-----------------------
## Transporter
### **Team: Crewmates**
The Transporter is a Crewmate that can change the locations of two random players at will.\
Players who have been transported are alerted with a blue flash on their screen.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Transporter | The percentage probability of the Transporter appearing | Percentage | 0% |
| Transport Cooldown | The cooldown of the Transporter's transport ability | Time | 25s |
| Max Uses | The amount of times the Transport ability can be used | Number | 5 |
| Transporter can use Vitals | Whether the Transporter has the ability to use Vitals | Toggle | False |
| Self Transport Cooldown | Self Transport Cooldown | Time | 25s |
| Self Transport Delay | Self Transport Delay | Time | 5s |

-----------------------
## Bodyguard
### **Team: Crewmates**
The bodyguard is a Crewmate that can protect another player from being killed and taking their place as the victim,\
with an option to also kill the attacker.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Bodyguard | The percentage probability of the Bodyguard appearing | Percentage | 0% |
| Guard Reset After Meeting | Guard Resets After Meeting | Toggle | False |
| Kills Attacker On Guard | Kills Attacker on Guard | Toggle | False |

-----------------------
## Imitator
### **Team: Crewmates**
The Imitator is a Crewmate that can mimic dead crewamtes.\
During meetings the Imitator can select who they are going to imitate the following round from the dead.\
They can choose to use each dead players as many times as they wish.
\
**NOTE:**
- The Imitator can't become the Mayor or the Snitch

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Imitator | The percentage probability of the Imitator appearing | Percentage | 0% |

-----------------------
## Tank
### **Team: Crewmates**
The Tank is a crewmate role with the ability to taunt other players.\
If a taunted player tries to attack the Tank, the attack fails.\
When this happens the Tank then gets the ability to counter attack and kill their attacker.\
Players taunted only reset if the Tank uses their Taunt ability again.\
\
**NOTE:**
- Taunt it lasts through meetings

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Tank | The percentage probability of the Tank appearing | Percentage | 0% |
| Taunt Cooldown | The cooldown of the Tank's Taunt ability | Time | 25s |
| Taunt Radius | The area of effect size when taunting | Factor | 1x |
| Max Taunt Count | The number of players that can be taunted at any one time | Number | 1 |

-----------------------
# Neutral Roles
## Amnesiac
### **Team: Neutral**
The Amnesiac is a Neutral role with no win condition.\
They have zero tasks and are essentially roleless.\
However, they can remember a role by finding a dead player.\
Once they remember their role, they go on to try win with their new win condition.\
If the Amnesiac doesn't remember a role once the minimum amount of crew are alive they will turn into the Shifter

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Amnesiac | The percentage probability of the Amnesiac appearing | Percentage | 0% |
| Amnesiac Gets Arrows | Whether the Amnesiac has arrows pointing to dead bodies | Toggle | False |
| Arrow Appear Delay | The delay of the arrows appearing after the person died | Time | 5s |
| Latest Turn Into Shifter | Minimum People Alive When Amnesiac Turns Into Shifter | Number | 5 |

-----------------------
## Guardian Angel
### **Team: Neutral**
The Guardian Angel is a Neutral role which aligns with the faction of their target.\
Their job is to protect their target at all costs.\
If their target loses, they lose.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Guardian Angel | The percentage probability of the Guardian Angel appearing | Percentage | 0% |
| Protect Cooldown | The cooldown of the Guardian Angel's Protect button | Time | 25s |
| Protect Duration | How long The Guardian Angel's Protect lasts | Time | 10s |
| Kill Cooldown Reset on Attack | The attackers kill cooldown after they attacked the protected target | Time | 2.5s |
| Max Uses | The amount of times the Protect ability can be used | Number | 5 |
| Show Protected Player | Who should be able to see who is Protected | Self / GA / Self + GA / Everyone | Self |
| Guardian Angel becomes on Target Dead | Which role the Guardian Angel becomes when their target dies | Crewmate / Amnesiac / Survivor / Jester | Crewmate |
| Target Knows GA Exists | Whether the GA's Target knows they have a GA | Toggle | False |
| GA Knows Targets Role | Whether the GA knows their target's role | Toggle | False |

-----------------------
## Survivor
### **Team: Neutral**
The Survivor is a Neutral role which can wins by simply surviving.\
However, if Lovers, or a Neutral Evil role wins the game, the survivor loses.\
In order to achieve this goal, the Survivor has two abilities:\
The "Vest" ability, which protects the Survivor and resets the kill cooldown of the attacker.\
The "Blank" ability, where they can fill a killers (this also includes the Sheriff) weapon with a blank. So, if the killer attempts to kill someone, the killer will miss their target, and their cooldowns will be triggered as usual.\
If the killer fires the "Blank", shields (e.g. Medic shield or Time Master shield) will not be triggered.\

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Survivor | The percentage probability of the Survivor appearing | Percentage | 0% |
| Vest Cooldown | The cooldown of the Survivor's Vest button | Time | 25s |
| Vest Duration | How long The Survivor's Vest lasts | Time | 10s |
| Kill Cooldown Reset on Attack | The attackers kill cooldown after they attacked the veste Survivor | Time | 2.5s |
| Max Uses | The amount of times the Vest ability can be used | Number | 5 |
| Blank Cooldown | The cooldown of the Survivor's blank ability | Time | 10s | 
| Number Of Blanks | The number of charges of the Survivor's blank ability | Number | 5 |

-----------------------
## Jester
### **Team: Neutral**
The Jester is a Neutral role with its own win condition.\
If they are voted out after a meeting, the game finishes and they win.\
However, the Jester does not win if the Crewmates, Impostors or another Neutral role wins.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Jester | The percentage probability of the Jester appearing | Percentage | 0% |
| Can Button | Whether the Jester Can Press the Button | Toggle | True |
| Has Impostor Vision | Jester Has Impostor Vision | Toggle | True |
| Can Vent | Whether the Jester Can Vent | Toggle | False |

-----------------------
## Executioner
### **Team: Neutral**
The Executioner is a Neutral role with its own win condition.\
Their goal is to vote out a player, specified in the beginning of a game.\
If that player gets voted out, they win the game.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Executioner | The percentage probability of the Executioner appearing | Percentage | 0% |
| Executioner becomes on Target Dead | Which role the Executioner becomes when their target dies | Crewmate / Amnesiac / Survivor / Jester | Crewmate |
| Can Button | Whether the Executioner Can Press the Button | Toggle | True |

-----------------------
## Phantom
### **Team: Neutral**
The Phantom is a Neutral role with its own win condition.\
They become half-invisible when they die and have to complete all their tasks without getting caught.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Phantom | The percentage probability of the Phantom appearing | Percentage | 0% |
| When Phantom Can Be Clicked | The amount of tasks remaining when the Phantom Can Be Clicked | Number | 5 |

-----------------------
## Arsonist
### **Team: Neutral**
The Arsonist is a Neutral role with its own win condition.\
They have two abilities, one is to douse other players with gasoline.\
The other is to ingite all doused players.\

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Arsonist | The percentage probability of the Arsonist appearing | Percentage | 0% |
| Douse Cooldown | The cooldown of the Arsonist's Douse button | Time | 25s |
| Douse Duration | The time that you need to stay next to a target in order to douse them | Time | 1s |
| Douse Radius | The size of the Douse | Factor | 1x |
| Max Player Douse | Max Player Douse | Number | 1 |
| Has Imposter Vision | Where the arsonist has imposter vision | Toggle | False |
| Arsonist Game End | Game Continues As Long As Arsonist Is Alive | Toggle | False |

-----------------------
## Plaguebearer
### **Team: Neutral**
The Plaguebearer is a Neutral role with its own win condition, as well as an ability to transform into another role.\
The Plaguebearer has one ability, which allows them to infect other players.\
Once infected, the infected player can go and infect other players via interacting with them.\
Once all players are infected, the Plaguebearer becomes Pestilence.\
The Pestilence is an unkillable force which can only be killed by being voted out, even their lover dying won't kill them.\
The Plaguebearer or Pestilence needs to be the last killer alive to win the game.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Plaguebearer | The percentage probability of the Plaguebearer appearing | Percentage | 0% |
| Infect Cooldown | The cooldown of the Plaguebearer's Infect button | Time | 25s |
| Pestilence Kill Cooldown | The cooldown of the Pestilence's Kill button | Time | 25s |
| Pestilence Can Vent | Whether the Pestilence can Vent | Toggle | False |

-----------------------
## Glitch
### **Team: Neutral**
The Glitch is a Neutral role with its own win condition.\
The Glitch's aim is to kill everyone and be the last person standing.\
The Glitch can Hack players, resulting in them being unable to report bodies and do tasks.\
Hacking prevents the hacked player from doing anything but walk around the map.\
The Glitch can Mimic someone, which results in them looking exactly like the other person.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Glitch | The percentage probability of The Glitch appearing | Percentage | 0% |
| Kill Cooldown | The cooldown of the Glitch's Kill button | Time | 30s |
| Mimic Cooldown | The cooldown of The Glitch's Mimic button | Time | 30s |
| Mimic Duration | How long The Glitch can Mimic a player | Time | 10s |
| Hack Cooldown | The cooldown of The Glitch's Hack button | Time | 30s |
| Hack Duration | How long The Glitch can Hack a player | Time | 10s |
| Hack Distance | How far away The Glitch can Hack someone from | Short / Normal / Long | Short |
| Can Vent | Whether the Glitch can use vents | Toggle | False |

-----------------------
## Juggernaut
### **Team: Neutral**
The Juggernaut is a Neutral role with its own win condition.\
The Juggernaut's aim is to kill everyone and be the last person standing.\

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Juggernaut | The percentage probability of Juggernaut appearing | Percentage | 0% |
| Kill Cooldown | The cooldown of the Juggernaut's Kill button | Time | 25s |
| Kill Cooldown Reduction | The cooldown reduction of the Juggernaut's Kill button after a kill is made | Time | 5s |
| Can Vent | Whether the Juggernaut can Vent | Toggle | False |

-----------------------
## Werewolf
### **Team: Neutral**
The Werewolf is a Neutral role with its own win condition.\
Although the Werwolf has a kill button, they can't use it unless they are Rampaged.\
Once the Werewolf rampages they gain Impostor vision and the ability to kill.\
However, unlike most killers their kill cooldown is really short.\
The Werewolf needs to be the last killer alive to win the game.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Werewolf | The percentage probability of the Werewolf appearing | Percentage | 0% |
| Rampage Cooldown | The cooldown of the Werewolf's Rampage button | Time | 25s |
| Rampage Duration | The duration of the Werewolf's Rampage | Time | 25s |
| Rampage Kill Cooldown | The cooldown of the Werewolf's Kill button | Time | 10s |
| Can Vent when Rampaged | Whether the Werewolf can Vent when Rampaged | Toggle | False |

-----------------------
## Lawyer
### **Team: Neutral**
The Lawyer is a neutral role that has a client.\
The client might be an Impostor or Neutral Killer which is not a Lover.\
Depending on the options, the client can also be a Jester.\
The Lawyer needs their client to win in order to win the game.\
Their client doesn't know that it is their client.\
If their client gets voted out, the Lawyer dies with the client.\
If their client dies, the Lawyer changes their role and becomes a different role (based on settings), which has a different goal to win the game.\
During a meeting the Lawyer can use their protection ability to prevent that player from being assassinate.\
\
How the Lawyer wins:
- Lawyer dead/alive, client alive and client wins: The Lawyer wins together with the team of the client.
- If their client is Jester and the Jester gets voted out, the Lawyer wins together with the Jester.

**NOTE:**
- If the client disconnects, the Lawyer will also turn into a different role depending on settings
- The Lawyer needs to figure out the role of their client depending on the options

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Lawyer | The percentage probability of the Lawyer appearing | Percentage | 0% |
| Target Can Be The Jester | Where the Lawyer can have a Jester as their client| Toggle | True |
| Lawyer Becomes On Target Dead | Lawyer Becomes On Target Dead | Crew / Amnesiac / Survivor / Jester  | Crew |
| Lawyer Vision | Lawyer vision multiplier | Factor | 1x |
| Lawyer Knows Target Role | Whether the lawyer can see their targets role | Toggle | True |

-----------------------
## Vulture
### **Team: Neutral**
The Vulture does not have any tasks, they have to win the game as a solo.\
The Vulture is a neutral role that must eat a specified number of corpses (depending on the options) in order to win.\
Depending on the options, when a player dies, the Vulture gets an arrow pointing to the corpse.\
If there is a Vulture in the game, there can't be a Cleaner.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Vulture | The percentage probability of the Vulture appearing | Percentage | 0% |
| Devour Cooldown | Devour Cooldown | Time | 25 |
| Number Of Corpses Needed To Be Eaten | Corpes needed to be eaten to win the game | Number | 3 |
| Can Vent | Whether the Vulture can use vents | Toggle | True |
| Show Corpse Arrows | Show Arrows Pointing Towards The Corpes | Toggle | True |

-----------------------
## Shifter
### **Team: Neutral**
The shifter is a Neutral role that can steal another players role. If they try to steal an Impostor role however they will be killed.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Shifter | The percentage probability of the Shifter appearing | Percentage | 0% |
| Shifter Cooldown | Shifter Cooldown | Time | 30s |
| Shifter Who Shifts | Who gets the Shifter role on Shift | NoImps / RegCrew / Nobody | NoImps |
| Shift Modifiers | Modifiers included on Shift | Toggle | True |

-----------------------
## Jackal
### **Team: Jackal**
The Jackal is part of an extra team, that tries to eliminate all the other players.\
The Jackal has no tasks and can kill Impostors, Crewmates and Neutrals.\
The Jackal (if allowed by the options) can select another player to be their Sidekick.
Creating a Sidekick removes all tasks of the Sidekick and adds them to the team Jackal. The Sidekick loses their current role (except if they're a Lover, then they play in two teams).
The "Create Sidekick Action" may only be used once per Jackal or once per game (depending on the options).
The Jackal can also promote Impostors to be their Sidekick, but depending on the options the Impostor will either really turn into the Sidekick and leave the team Impostors or they will just look like the Sidekick to the Jackal and remain as they were.\
Also if a Spy or Impostor gets sidekicked, they still will appear red to the Impostors.

The team Jackal enables multiple new outcomes of the game, listing some examples here:
- The Impostors could be eliminated and then the crew plays against the team Jackal.
- The Crew could be eliminated, then the Team Jackal fight against the Impostors (The Crew can still make a task win in this scenario)

The priority of the win conditions is the following:
1. Crewmate Mini lose by vote
2. Jester wins by vote
3. Arsonist win
4. Team Impostor wins by sabotage
5. Team Crew wins by tasks (also possible if the whole Crew is dead)
6. Lovers among the last three players win
7. Team Jackal wins by outnumbering (When the team Jackal contains an equal or greater amount of players than the Crew and there are 0 Impostors left and team Jackal contains no Lover)
8. Team Impostor wins by outnumbering (When the team Impostors contains an equal or greater amount of players than the Crew and there are 0 players of the team Jackal left and team Impostors contains no Lover)
9. Team Crew wins by outnumbering (When there is no player of the team Jackal and the team Impostors left)

**NOTE:**
- The Jackal (and their Sidekick) may be killed by a Sheriff.
- A Jackal cannot target the Mini, while it's growing up. After that they can kill it or select it as its Sidekick.
- The Crew can still win, even if all of their members are dead, if they finish their tasks fast enough (That's why converting the last Crewmate with tasks left into a Sidekick results in a task win for the crew.)

If both Impostors and Jackals are in the game, the game continues even if all Crewmates are dead. Crewmates may still win in this case by completing their tasks. Jackal and Impostor have to kill each other.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Jackal | The percentage probability of the Jackal appearing | Percentage | 0% |
| Kill Cooldown | Kill cooldown | Time | 25s |
| Jackal and Sidekick have Impostor vision | Where the Jackal has Impostor vision | Toggle | True |
| Can Vent | Where the Jackal can use vents | Toggle | True |
| Can Create a Sidekick | Yes/No | Toggle | True |
| Create Sidekick Cooldown | Cooldown before a Sidekick can be created | Toggle | True |
| Jackals can make an Impostor to their Sidekick | Yes/No (to prevent a Jackal from turning an Impostor into a Sidekick, if they use the ability on an Impostor they see the Impostor as Sidekick, but the Impostor isn't converted to Sidekick. If this option is set to "No" Jackal and Sidekick can kill each other.) | Toggle | True |
| Jackals promoted from Sidekick can create a Sidekick | Yes/No (to prevent the Jackal team from growing) | Toggle | True |

-----------------------
## Sidekick
### **Team: Jackal**
Gets assigned to a player during the game by the "Create Sidekick" ability of the Jackal and joins the Jackal in their quest to eliminate all other players.\
Upon the death of the Jackal (depending on the options), they might get promoted to Jackal themself and potentially even assign a Sidekick of their own.\
\
**NOTE:**
- A player that converts into a Sidekick loses their previous role and tasks (if they had one).
- The Sidekick may be killed by a Sheriff.
- The Sidekick cannot target the Mini, while it's growing up.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Jackal/Sidekick Kill Cooldown | Uses the same kill cooldown setting as the Jackal | Time | 25s |
| Sidekick gets promoted to Jackal on Jackal death |  Yes/No | Toggle | False |
| Sidekick Can Kill | Where the Sidekick has the kill ability | Toggle | True |
| Sidekick Can Vent | Where the Sidekick can use vents | Toggle | True |

-----------------------
## Bomber
### **Team: Neutral**
The Bomber is a Neutral role that can plant bombs on other players\
and get them to kill for them or they die themselves when the timer ends.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Bomber | The percentage probability of the Bomber appearing | Percentage | 0% |
| Place Bomb Cooldown | The plant bomb cooldown | Time | 25s |
| Place Bomb Timer Delay | The time is takes for the bomb victim to find out they have a bomb on them | Time | 5s |
| Bomb Timer | The time it takes for the bomb to explodes | Time | 20s |
| Bomb Indicator | Bomb Indicator Every X seconds | Time | 5s |
| Hot Potato Mode | Hot Potato Mode Enabled | Toggle | False |
| Can Vent | Whether the Bomber can vent | Toggle | False |

-----------------------
## Joker
### **Team: Neutral**
The Joker is an Neutral role that can place decoys of other crewmates.\
To win the Joker must get a number of those decoys killed to win.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Joker | The percentage probability of the Joker appearing | Percentage | 0% |
| Decoy Cooldown | The cooldown of the Joker's Decoy ability | Time | 25s |
| Number Of Decoys Needed To Be Killed | Decoys needed to be killed to win the game | Number | 3 |

-----------------------
## Poltergeist
### **Team: Neutral**
The Poltergeist is an Neutral role with its own win condition.\
They become half-invisible when they die and have to get enough fake bodies reported without getting caught.\
Fake dead bodies can be cleared by the crew by standing next to them for 5 seconds.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Poltergeist | The percentage probability of the Poltergeist appearing | Percentage | 0% |
| Prank Cooldown | The cooldown for using the Poltergeist's Prank ability | Time | 25s |
| Number Of Bodies Needed To Be Reported | Dead Bodies needed to be reported to win the game | Number | 3 |

-----------------------
## Doomsayer
### **Team: Neutral**
The Doomsayer is an Neutral role with its own win condition.\
During meetings the Doomsayer has the ability to guess a crewmates role and assasinate them.\
To win the Doomsayer must correctly guess the required number of roles. 

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Doomsayer | The percentage probability of the Doomsayer appearing | Percentage | 0% |
| Observe Cooldown | The cooldown for using the Doomsayer's Observe ability | Time | 25s |
| Number Of Guesses Needed | Correct assasination guesses needed to win the game | Number | 3 |

-----------------------
## Baker
### **Team: Neutral**
The Baker is a Neutral role with the ability to give Bread to other players.\
When enough players have been given Bread, the Baker becomes Famine.\
If less than 3 players are alive and they have not yet transformed, the Baker will die of starvation.\
All players without Bread will die of starvation the round after Famine transforms.\ 
If they are killed before then, the starvation will not occur.\
Players with Bread survive for 3 more rounds before starving and will be alerted that the Famine has begun. \
The Famine has the ability to speed up a players starvation by one round.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Baker | The percentage probability of the Baker appearing | Percentage | 0% |
| Bread Cooldown | The cooldown of the Baker's bread ability | Time | 25s |
| Bread Count | The number of players to have bread that begins the Famine | Number | 3 |
| Famine Starve Cooldown | The cooldown of the Famine's Starve ability | Time | 25s |
| Rounds To Starve | The number of rounds before a player starves during Famine | Number | 3 |
| Famine Can Vent | Whether the Famine can Vent | Toggle | False |

-----------------------
## Berserker
### **Team: Neutral**
The Berserker is a Neutral role with the ability to kill other players.\
After the first kill the Berserkers kill cooldown is halved.\
After the second kill the Berserker gains the Berserk ability which causes any player who interacts with them to die.\
When 3 players have been killed, the Berserker becomes War.\
War is an unkillable force which can only be killed by being voted out.\
War has the ability to kill 2 players in a single attack if their victims are close together.\
The Berserker or War needs to be the last killer alive to win the game.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Berserker | The percentage probability of the Berserker appearing | Percentage | 0% |
| Kill Cooldown | The cooldown of the Berserker's kill ability | Time | 25s |
| Berserk Cooldown | The cooldown of the Berserker's berserk ability | Time | 25s |
| Berserk Duration | The duration of the Berserker's berserk ability | Time | 10s |
| War Kill Cooldown | The cooldown of the War's kill ability | Time | 25s |
| War Can Vent | Whether the War can Vent | Toggle | False |

-----------------------
## Pelican
### **Team: Neutral**
The Pelican is a Neutral role with the ability to devour other players.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Pelican | The percentage probability of the Pelican appearing | Percentage | 0% |
| Devour Cooldown | The cooldown of the Pelican's devour ability | Time | 25s |
| Can Vent | Whether the Pelican can Vent | Toggle | False |

-----------------------
# Impostor Roles
## Grenadier
### **Team: Impostors**
The Grenadier is an Impostor that can throw smoke grenades.\
During the game, the Grenadier has the option to throw down a smoke grenade which blinds crewmates so they can't see.\
However, a sabotage and a smoke grenade can not be active at the same time.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Grenadier | The percentage probability of the Grenadier appearing | Percentage | 0% |
| Flash Grenade Cooldown | The cooldown of the Grenadier's Flash button | Time | 25s |
| Flash Grenade Duration | How long the Flash Grenade lasts for | Time | 10s |
| Flash Radius | How wide the flash radius is | Factor | 1x |
| Indicate Flashed Crewmates | Whether the Grenadier can see who has been flashed | Toggle | False |
| Can Vent | Whether the Grenadier can Vent | Toggle | False |

-----------------------
## Morphling
### **Team: Impostors**
The Morphling is an Impostor that can Morph into another player.\
At the beginning of the game and after every meeting, they can choose someone to Sample.\
They can then Morph into that person at any time for a limited amount of time.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Morphling | The percentage probability of the Morphling appearing | Percentage | 0% |
| Morph Cooldown | The cooldown of the Morphling's Morph button | Time | 25s |
| Morph Duration | How long the Morph lasts for | Time | 10s |
| Can Vent | Whether the Morphling can Vent | Toggle | False |

-----------------------
## Swooper
### **Team: Impostors**
The Swooper is an Impostor that can temporarily turn invisible.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Swooper | The percentage probability of the Swooper appearing | Percentage | 0% |
| Swoop Cooldown | The cooldown of the Swooper's Swoop button | Time | 25s |
| Swoop Duration | How long the Swooping lasts for | Time | 10s |
| Can Vent | Whether the Swooper can Vent | Toggle | False |

-----------------------
## Poisoner
### **Team: Impostors**
The Poisoner is an Impostor who has to poison another play instead of kill.\
When they poison a player, the poisoned player dies either upon the start of the next meeting or after a set duration.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Poisoner | The percentage probability of the Poisoner appearing | Percentage | 0% |
| Poison Cooldown | The cooldown of the Poisoner's Poison button | Time | 25s |
| Poison Kill Delay | The delay of the kill after being poisoned | Time | 5s |
| Can Vent | Whether the Poisoner can Vent | Toggle | False |

-----------------------
## Traitor
### **Team: Impostors**
If all Impostors die before a certain point in the game, a random crewmate is selected to become the Traitor.\
The Traitor has no additional abilities and their job is simply to avenge the dead Impostors.\
Once this player has turned into the Traitor their alliance sits with the Impostors.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Traitor | The percentage probability of the Traitor appearing | Percentage | 0% |
| Latest Spawn | The minimum number of people alive when a Traitor can spawn | Number | 5 |
| Traitor Won't Spawn if Neutral Killing are Alive | Whether the Traitor won't spawn if any Neutral Killing roles are alive | Toggle | False |

-----------------------
## Blackmailer
### **Team: Impostors**
The Blackmailer is an Impostor that can silence people in meetings.\
During each round, the Blackmailer can go up to someone and blackmail them.\
This prevents the blackmailed person from speaking during the next meeting.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Blackmailer | The percentage probability of the Blackmailer appearing | Percentage | 0% |
| Blackmail Cooldown | The cooldown of the Blackmailer's Blackmail button | Time | 10s |

-----------------------
## Janitor
### **Team: Impostors**
The Janitor is an Impostor that can clean up bodies.\
Both their Kill and Clean ability by default have a shared cooldown, meaning they have to choose which one they want to use.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Janitor | The percentage probability of the Janitor appearing | Percentage | 0% |
| Trigger Both Cooldowns | If set to true, casting clean will also trigger cooldown of the kill button and vice versa (but the two cooldowns may vary) | Toggle | False |

-----------------------
## Miner
### **Team: Impostors**
The Miner is an Impostor that can create new vents.\
These vents only connect to each other, forming a new passway.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Miner | The percentage probability of the Miner appearing | Percentage | 0% |
| Mine Cooldown | The cooldown of the Miner's Mine button | Time | 25s |

-----------------------
## Undertaker
### **Team: Impostors**
The Undertaker is an Impostor that can drag and drop bodies.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Undertaker | The percentage probability of the Undertaker appearing | Percentage | 0% |
| Drag Cooldown | The cooldown of the Undertaker Drag ability | Time | 25s |
| Can Vent | Whether the Undertaker can Vent | Toggle | False |
| Can Vent while Dragging | Whether the Undertaker can Vent when they are Dragging a Body | Toggle | False |

-----------------------
## Camouflager
### **Team: Impostors**
The Camouflager is an Impostor that can turn everyone into colorless characters.\
Everyone then goes grey for a certain period of time, along with their names disappearing, making them become unrecognizable.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Camouflager | The percentage probability of the Camouflager appearing | Percentage | 0% |
| Camouflage Cooldown | The cooldown of the Camouflager's Camouflage button | Time | 25s |
| Camouflage Duration | How long the Camouflage lasts for | Time | 10s |

-----------------------
## Bounty Hunter
### **Team: Impostors**
The Bounty Hunter is an Impostor, that continuously get bounties (the targeted player doesn't get notified).\
The target of the Bounty Hunter swaps after every meeting and after a configurable amount of time.\
If the Bounty Hunter kills their target, their kill cooldown will be a lot less than usual.\
Killing a player that's not their current target results in an increased kill cooldown.\
Depending on the options, there'll be an arrow pointing towards the current target.\
\
**NOTE:**
- The target won't be an Impostor, a Spy or the Bounty Hunter's Lover.
- Killing the target resets the timer and a new target will be selected.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Bounty Hunter | The percentage probability of the Bounty Hunter appearing | Percentage | 0% |
| Duration After Which Bounty Changes | - | Time | 60s |
| Cooldown After Killing Bounty | - | Time | 3s |
| Additional Cooldown After Killing Others | Time will be added to the normal impostor cooldown if the Bounty Hunter kills a not-bounty player | Time | 20s |
| Show Arrow Pointing Towards The Bounty | If set to true an arrow will appear (only visiable for the Bounty Hunter) | Toggle | True |
| Bounty Hunter Arrow Update Interval | Sets how often the position is being updated | Time | 15s |

-----------------------
## Warlock
### **Team: Impostors**
The Warlock is an Impostor, that can curse another player (the cursed player doesn't get notified).\
If the cursed person stands next to another player, the Warlock is able to kill that player (no matter how far away they are).\
Performing a kill with the help of a cursed player, will lift the curse and it will result in the Warlock being unable to move for a configurable amount of time.\
The Warlock can still perform normal kills, but the two buttons share the same cooldown.\
\
**NOTE:**
- The Warlock can always kill their Impostor mates (and even themself) using the "cursed kill"
- If there is a Warlock in the game, there can't be a Vampire
- Performing a normal kill, doesn't lift the curse

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Warlock | The percentage probability of the Warlock appearing | Percentage | 0% |
| Curse Cooldown | Cooldown for using the Curse and curse Kill | Time | 0% |
| Curse Root Time | Time the Warlock is rooted in place after killing using the curse | Time | 3s |
| Trigger Both Cooldowns | If set to true, casting a spell will also trigger cooldown of the kill button and vice versa (but the two cooldowns may vary) | Toggle | False |
| Can Vent | Whether the Warlock can Vent | Toggle | False |

-----------------------
## Witch
### **Team: Impostors**
The Witch is an Impostor who has the ability to cast a spell on other players.\
During the next meeting, the spellbound player will be highlighted and they'll die right after the meeting.\
There are multiple options listed down below with which you can configure to fit your taste.\
Similar to the Vampire, shields and blanks will be checked twice (at the end of casting the spell on the player and at the end of the meeting, when the spell will be activated).\
This can result in players being marked as spelled during the meeting, but not dying in the end (when they get a shield or the Witch gets blanked after they were spelled by the Witch).\
If the Witch dies before the meeting starts or if the Witch is being guessed during the meeting, the spellbound players will be highlighted but they'll survive in any case.\
Depending on the options you can choose whether voting the Witch out will save all the spellbound players or not.\
\
**NOTE:**
- The spellbound players will die before the voted player dies (which might trigger e.g. trigger an Impostor win condition, even if the Witch is the one being voted)

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Witch | The percentage probability of the Witch appearing | Percentage | 0% |
| Hex Spell Casting Cooldown | - | Time | 30s |
| Hex Additional Cooldown | The spell casting cooldown will be increased by the amount you set here after each spell | Time | 10s |
| Witch Can Spell Everyone | If set to false, the witch can't spell the Spy and other Impostors | Toggle | True |
| Witch Spell Casting Duration | The time that you need to stay next to the target in order to cast a spell on it | Time | 1s |
| Trigger Both Cooldowns | If set to true, casting a spell will also trigger cooldown of the kill button and vice versa (but the two cooldowns may vary) | Toggle | False |
| Voting The Witch Saves All The Targets | If set to true, all the cursed targets will survive at the end of the meeting | Toggle | True |
| Can Vent | Whether the Witch can Vent | Toggle | False |

-----------------------
## Ninja
### **Team: Impostors**
The Ninja is an Impostor who has the ability to kill another player all over the map.\
You can mark a player with your ability and by using the ability again, you jump to the position of the marked player and kill it.\
Depending on the options you know where your marked player is.\
If the Ninja uses its ability, it will leave a trace (leaves) for a configurable amount of time where it activated the ability and additionally where it killed the before marked player.\
When performing a ninja ability kill, the ninja can be invisible for some seconds (depends on options)\
\
**NOTE:**
- The Ninja has a 5 second cooldown after marking a player
- The trace has a darker (black) or lighter (white) color depending on the players color that will fade into green
- The mark on the marked player will reset after a meeting or after using the ability to kill the marked player. Performing a normal kill will **NOT** reset the mark
- If the Ninja tries to kill a shielded player (e.g. Medic shield, Shield last game first kill ), the kill will not be performed
- If the Ninja tries to kill the Time Master while the shield is active, the Ninja won't teleport to the players position, but the Time Master shield will still be activated
- If the marked target is on a different floor on Submerged, the arrow will always point to the elevator

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Ninja | The percentage probability of the Ninja appearing | Percentage | 0% |
| Ninja Mark Cooldown | Cooldown for using the Mark/Assasinate ability | Time | 25s |
| Ninja Knows Location Of Target | If enabled an arrow indicates the direction of the Ninjas target | Toggle | False |
| Trace Duration | The time that the leaves remain after a kill | Time | 5s |
| Time Till Trace Color Has Faded | Time Till Trace Color Has Faded | Time | 2s |
| Invisible Duration | Time The Ninja Is Invisible | Time | 10s |
| Can Vent | Whether the Ninja can Vent | Toggle | False |

-----------------------
## Astral
### **Team: Impostors**
The Astral is an Impostor who can leave their physical form and kill as a ghost,\ 
however if they do not kill within a certain time frame, they will stay dead.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Astral | The percentage probability of the Astral appearing | Percentage | 0% |
| Astral Cooldown | Astral Form Cooldown | Time | 25s |
| Astral Duration | Astral Form Duration | Time | 10s |
| Can Vent | Whether the Astral can Vent | Toggle | False |

-----------------------
## Necromancer
### **Team: Impostors**
The Necromancer is an Impostor who can raise dead players and make them a Ghoul.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Necromancer | The percentage probability of the Necromancer appearing | Percentage | 0% |
| Raise Duration | The time that you need to stay next to the a body in order to raise the dead player | Time | 1s |
| Raise Cooldown | Cooldown for using the Raise ability | Time | 10s |
| Raise Additional Cooldown | The spell casting cooldown will be increased by the amount you set here after each raise | Time | 10s |
| Raise Charges | The number of times the Necromancer can raise a dead player | Number | 5 |
| Trigger Both Cooldowns | If set to true, casting raise will also trigger cooldown of the kill button and vice versa (but the two cooldowns may vary) | Toggle | False |
| Can Vent | Whether the Necromancer can Vent | Toggle | False |

-----------------------
## Scorpion
### **Team: Impostors**
The Scorpion is an Impostor who can mark a player for teleportation and teleport that player to them.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Scorpion | The percentage probability of the Scorpion appearing | Percentage | 0% |
| Teleport Cooldown | Cooldown for using the Teleport ability | Time | 10s |
| Scorpion Knows Target Location | Show an arrow pointing to the marked target | Toggle | True |
| Can Vent | Whether the Scorpion can Vent | Toggle | False |

-----------------------
## Outlaw
### **Team: Impostors**
The Outlaw is an Impostor who can kill twice in a row within a certain time frame.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Outlaw | The percentage probability of the Outlaw appearing | Percentage | 0% |
| Kill Cooldown | Cooldown for using the Kill ability | Time | 10s |
| Second Kill Cooldown | Time window that Outlaw can kill again before cooldown is incurred | Time | 10s |
| Outlaw Vent | Whether the Outlaw can Vent | Toggle | False |

-----------------------
## Banshee
### **Team: Impostors**
The Banshee is an Impostor ghost role that can scare the living and root them in place.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Banshee | The percentage probability of the Banshee appearing | Percentage | 0% |
| Scare Cooldown | Cooldown for using the Scare ability | Time | 25s |
| Scare Duration | Time that the Scare target will be rooted | Time | 3s |

-----------------------
## Sniper
### **Team: Impostors**
The Sniper is an Impostor role that can kill players from a distance.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Sniper | The percentage probability of the Sniper appearing | Percentage | 0% |
| Snipe Cooldown | Cooldown for using the Snipe ability | Time | 25s |
| Can Kill Impostors | Sniper Can Kill Impostors | Toggle | False |
| Can Vent | Whether the Sniper can Vent | Toggle | False |

-----------------------
## Possessor
### **Team: Impostors**
The Possessor is an Impostor role that can take control of players and kill them.

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Possessor | The percentage probability of the Possessor appearing | Percentage | 0% |
| Possess Cooldown | Cooldown for using the Possess ability | Time | 25s |
| Possess Casting Duration | The time that you need to stay next to the target in order to cast a spell on it | Time | 1s |
| Possess Delay | The time after casting before the Possessor takes control of their victim | Time | 5s |
| Possess Kill Cooldown | Cooldown for using the Kill ability once a victim is possessed | Time | 5s |
| Can Vent | Whether the Possessor can Vent | Toggle | False |

-----------------------
## Vampire
### **Team: Impostors**
The Vampire is an Impostor role that can only kill when lights are off.\
To assist in the killing the Vampire has a seperate lights out ability.\
During lights out the Vampire speeds up, turns black and their name becomes red and shows as "VAMPIRE"

### Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Vampire | The percentage probability of the Vampire appearing | Percentage | 0% |
| Lights Cooldown | Cooldown for using the Lights ability | Time | 25s |
| Lights Duration | Duration of the Lights ability | Time | 25s |
| Kill Cooldown | Cooldown for using the Kill ability | Time | 25s |
| Post Meeting Grace Period | Duration after a meeting when a Vampire doesn't show as a Vampire | Time | 10s |
| Can Vent | Whether the Vampire can Vent | Toggle | False |