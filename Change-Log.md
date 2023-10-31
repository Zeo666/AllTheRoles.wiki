# Change Log

  <details>
    <summary> v0.11.6 BETA </summary>
    <ul>
    <li>Added: Pelican neutral killing role</li>
    <li>Updated: </li>
    <li>Fixed: </li>
    <li>Fixed: Several smaller bugs/errors</li>
    </ul>
  </details>
  <details>
    <summary> v0.11.5 BETA </summary>
    <ul>
    <li>Added: Berserker/War neutral killing roles</li>
    <li>Updated: Removed Vent trap role report chat info</li>
    <li>Updated: Overlay handler to be more efficient</li>
    <li>Fixed: Jackal and Pestilence are now affected by the Diseased modifier</li>
    <li>Fixed: Jackal spawn chance set to 50% by default</li>
    <li>Fixed: The red Ninja tracking arrow now only shows for the Ninja</li>
    <li>Fixed: Impostor assassin kills should properly reset if their role is taken</li>
    <li>Fixed: Doomsayer report chat text should now appear correctly</li>
    <li>Fixed: Impostors no longer have a shared kill cooldown when either one kills</li>
    <li>Fixed: Several smaller bugs/errors</li>
    </ul>
  </details>
  <details>
    <summary> v0.11.4 BETA </summary>
    <ul>
    <li>Fixed: Reverted BepInEx to version 6.0.0-be.671 to prevent fatal error on startup</li>
    </ul>
  </details>
  <details>
    <summary> v0.11.3 BETA </summary>
    <ul>
    <li>Added: Submerged 2023.8.2 compatibility</li>
    <li>Added: Discord support</li>
    <li>Added: Host information to the lobby settings text</li>
    <li>Added: Random spawning option</li>
    <li>Added: Role category subheaders</li>
    <li>Added: Better post meeting object clearing logic</li>
    <li>Added: Better disconnect handling</li>
    <li>Added: Buff/Debuff functionality for Disease and Bounty Hunter</li>
    <li>Added: Attack/Defense functionality logic</li>
    <li>Updated: Reactor to version 2.2.0</li>
    <li>Updated: BepInEx to version 6.0.0-be.674</li>
    <li>Updated: Chinese language support</li>
    <li>Updated: Main menu version text should now correctly update on language change</li>
    <li>Updated: Draft selection text now takes into account font size</li>
    <li>Updated: Draft selection now starts with a turn randomiser screen</li>
    <li>Updated: Lobby game settings text now takes into account font size</li>
    <li>Updated: All role spawn chance settings are now set to 50% by default</li>
    <li>Updated: Updated several other option default values</li>
    <li>Updated: UI side buttons (Lobby settings/Zoom in & out) should take into account the current map being played (ie. submerged)</li>
    <li>Updated: Doomsayer chat text has been updated to support different languages</li>
    <li>Updated: Better Impostor kill button cooldown timer handling</li>
    <li>Updated: The vent trap now roots players and alerts the Trapper</li>
    <li>Fixed: Impostor button modifiers not spawning</li>
    <li>Fixed: Professional dead bodies not being removed after meetings</li>
    <li>Fixed: Sheriff first round kill prevention not working after the first game</li>
    <li>Fixed: Amnesiac remembering a role that utilises a player menu and causing the player to morph on use</li>
    <li>Fixed: Doomsayer not being able to shoot multiple times if they shoot correctly</li>
    <li>Fixed: Player tracking icons now have the name showing correctly</li>
    <li>Fixed: Avenger not showing as dead when target is killed in meeting</li>
    <li>Fixed: Imitator having assassinate buttons after being the Sheriff</li>
    <li>Fixed: Assassin chat info not showing the role text correctly</li>
    <li>Fixed: Settings screen disapearing on map show</li>
    <li>Fixed: Several smaller bugs/errors</li>
    <li>Removed: LobbySize game setting for stability purposes</li>
    </ul>
  </details>
  <details>
    <summary> v0.11.2 BETA </summary>
    <ul>
    <li>Added: Bread button graphics for the Baker</li>
    <li>Added: Starve button graphics for the Famine</li>
    <li>Added: Scare button graphics for the Banshee</li>
    <li>Added: Possess kill button graphics for the Possessor</li>
    <li>Updated: Draft selection scroll now scrolls further for those on extra wide resolutions</li>
    <li>Updated: More game elements now support language translation</li>
    <li>Fixed: Traitor not spawning correctly</li>
    <li>Fixed: Traitor spawning without a visible kill button</li>
    <li>Fixed: Professional causing duplicate body reports</li>
    </ul>
  </details>
  <details>
    <summary> v0.11.1 BETA </summary>
    <ul>
    <li>Fixed: Classic game mode not loading roles correctly under certain circumstances</li>
    </ul>
  </details>
  <details>
    <summary> v0.11.0 BETA </summary>
    <ul>
    <li>Added: Compatibility with Among Us version 2023.7.12</li>
    <li>Added: New "Draft" game mode</li>
    <li>Added: Tank crewmate killer role</li>
    <li>Added: Doomsayer neutral evil role</li>
    <li>Added: Baker/Famine neutral killer role</li>
    <li>Added: Professional killer only modifier</li>
    <li>Added: "Lobby Size" game setting</li>
    <li>Added: "Max Emergency Meetings" game setting</li>
    <li>Added: Chat notifications during meetings</li>
    <li>Added: Can now view game settings in game</li>
    <li>Added: New client settings to view role summary, ghost see tasks/roles/modifiers etc</li>
    <li>Added: Many new button graphics</li>
    <li>Updated: Bomber has been given the kill ability</li>
    <li>Updated: Poltergeist has been reworked. New Prank ability using fake dead bodies and new win condition</li>
    <li>Updated: Joker has been reworked. New Decoy ability using fake players</li>
    <li>Updated: Vampire has been reworked slightly. New Transform ability available during lights sabotage</li>
    <li>Updated: Detective examine reworked to be only usable after inspecting a chalk outline</li>
    <li>Updated: Vulture will become infected if they eat an infected dead body</li>
    <li>Updated: Guardian Angel can again become the Poltergiest</li>
    <li>Updated: Investigator can use cameras regardless of settings</li>
    <li>Updated: "Tasks To Unlock Cameras" game setting default value is now 0</li>
    <li>Updated: Mystic "Arrow Duration" game setting default value is now 1 second with a max value of 3 seconds</li>
    <li>Updated: Priest holy ground prevents all kills</li>
    <li>Updated: "Hide Obstructed Player Names" setting only works on living crewmates</li>
    <li>Updated: Added Shifter to Assassin selection menu if Amnesiac is selected</li>
    <li>Updated: A Bounty Hunter's bounty can't be their lawyer</li>
    <li>Updated: Swapper meeting buttons now moved to the right of the player beans</li>
    <li>Updated: Sheriff can have the swapper modifier</li>
    <li>Updated: Morphling sample timer set to 0 on game start and after meeting</li>
    <li>Updated: Morphling egg animation shows as grey during Camo Comms</li>
    <li>Updated: The Ghoul dies if the Necromancer dies or is voted out</li>
    <li>Updated: Imitator can't select disconnected players</li>
    <li>Updated: Avenger arrow doesn't show when the Avenger is visible</li>
    <li>Updated: New Lawyer protect icon image</li>
    <li>Fixed: A Bounty Hunter's current bounty can't be the same as the previous bounty</li>
    <li>Fixed: Screen flashes not working consistently</li>
    <li>Fixed: Imitator not having any options after the first selection as the host</li>
    <li>Fixed: Vigilante tracker arrows not following their targets after the first tracked target</li>
    <li>Fixed: Medium Spirit ability failing when the killer has disconnected</li>
    <li>Fixed: Detective Examine ability failing when the killer has disconnected</li>
    <li>Fixed: Souls spawning when Medium is dead</li>
    <li>Fixed: Chalk outlines spawning when Detective is dead</li>
    <li>Fixed: Ninja invis duration game setting being 0 by default</li>
    <li>Fixed: Vulture eating bodies through walls</li>
    <li>Fixed: Deputy spawning without the Sheriff</li>
    <li>Fixed: Priest sanctify having infinite uses</li>
    <li>Fixed: Survivor winning with Phantom or Poltergeist</li>
    <li>Fixed: Bounty Hunter having a longer than normal kill cd at start of game or after meeting</li>
    <li>Fixed: Glitch/Mystic/Transporter not being assigned to a client correctly</li>
    <li>Fixed: Engineer sealed vents for next round showing for everyone in the current round</li>
    <li>Fixed: Hide and Seek settings not showing correctly in the lobby</li>
    <li>Fixed: Transporter, Glitch & Mystic menus from not opening sometimes</li>
    <li>Fixed: Transporter, Glitch & Mystic menus from not closing on use</li>
    <li>Fixed: Swapper Buttons showing on players who've been shot during the meeting</li>
    <li>Fixed: When a Lover becomes a Shifter and looses their modifier but can still see lovers chat</li>
    <li>Fixed: Holy ground not disappearing on Priest death</li>
    <li>Fixed: Scorpion teleport ability not reseting when target dies</li>
    <li>Fixed: Imitator not having any kill data</li>
    <li>Fixed: Zoom buttons now correctly positioned and scaled</li>
    <li>Fixed: Player select menu staying open on meeting start</li>
    <li>Fixed: Phantom sometimes not having any tasks to do</li>
    <li>Fixed: Imitator not working on disconnected players</li>
    <li>Fixed: Vigilante map blips remaining when the tracked player dies</li>
    <li>Fixed: Medium arrows staying around after Medium dies</li>
    <li>Fixed: Lawyer protect not working if the protection happens after an assassin has opened their guessing menu</li>
    <li>Fixed: Assassinate ability not being assigned to roles if EnableModifiers is disabled</li>
    <li>Fixed: Several smaller bugs/errors</li>
    </ul>
  </details>
  <details>
    <summary> v0.10.3 BETA </summary>
    <ul>
    <li>Added: "Sheriff No First Round Kill" game setting</li>
    <li>Added: "Hide Obstructed Player Names" game setting</li>
    <li>Added: "No Cameras First Round" game setting</li>
    <li>Added: "Tasks To Unlock Cameras" game setting</li>
    <li>Updated: Assigning role targets logic can now handle duplicate roles for AllAny</li>
    <li>Updated: Medic shield flash no longer appears if the player is dead</li>
    <li>Updated: Better handling if role creation fails</li>
    <li>Updated: Modifiers are now removed when players become Haunter or Phantom</li>
    <li>Fixed: Error which caused ability buttons to not work</li>
    <li>Fixed: Imp blips should now disappear on Snitch death</li>
    <li>Fixed: Red screen of death</li>
    <li>Fixed: Lover target not showing in the task panel</li>
    <li>Fixed: Several smaller bugs/errors</li>
    </ul>
  </details> 
  <details>
    <summary> v0.10.2 BETA </summary>
    <ul>
    <li>Added: New "All Any" game mode</li>
    <li>Updated: The Guardian Angel now can't become the Poltergeist in case their target wins</li>
    <li>Fixed: Investigator footprints not appearing</li>
    <li>Fixed: The target of Executioner not showing after shift</li>
    <li>Fixed: Joker with chameleon having their name disappear while decoyed</li>
    <li>Fixed: Trapper vent trap info not resetting after meeting</li>
    <li>Fixed: The Survivors blank ability showing the wrong amount of charges left</li>
    <li>Fixed: Arsonist ignite not working correctly</li>
    <li>Fixed: Several smaller bugs/errors</li>
    </ul>
  </details> 
  <details>
    <summary> v0.10.1 BETA </summary>
    <ul>
    <li>Updated: Chinese translation</li>
    <li>Fixed: Avenger causing black screens after meeting if they disconnected</li>
    <li>Fixed: Bomber icon appearing in meeting if bomb hasn't activated yet</li>
    <li>Fixed: All Survivors are now checked if they have blanked someone</li>
    <li>Fixed: Certain impostor roles spawning as the Blackmailer for the client</li>
    <li>Fixed: Blackmailer ability not working</li>
    <li>Fixed: Several smaller bugs/errors</li>
    </ul>
  </details> 
  <details>
    <summary> v0.10.0 BETA </summary>
    <ul>
    <li>Added: Compatibility for Among Us version 2023.3.28</li>
    <li>Added: Imitator crewmate role</li>
    <li>Updated: BepInEx to version 6.0.0-be.668</li>
    <li>Updated: Tracked targets now show on the map for the Vigilante</li>
    <li>Updated: Revealed impostors (and neutral killers) now show on the map for the Snitch</li>
    <li>Updated: Lobby settings are now paged</li>
    <li>Updated: Added extra checks for when the swapper swaps players</li>
    <li>Updated: Repositioned Mayor vote dump icons in meeting to not be on top of player beans</li>
    <li>Updated: Reduced assassin icon size</li>
    <li>Updated: Assassin selection window now uses paging</li>
    <li>Fixed: Assassinating a player without a modifier and them not showing as dead in meeting</li>
    <li>Fixed: Colour blind text position in meeting and in game</li>
    <li>Fixed: Amnesiac remembering a dead Transporter and not becoming that role</li>
    <li>Fixed: Bomb exploding not working sometimes</li>
    <li>Fixed: Spy admin map showing duplicate blips</li>
    <li>Fixed: Role history data in end game summary for the Sheriff/Deputy & Jackal/Sidekick</li>
    <li>Fixed: Many smaller bugs/errors</li>
    </ul>
  </details> 