# Table of contents


# Preparation
In this guide you will have to edit text. Simply use a text editor for that such as Atom, NotePad++, VIM and many other ones would work fine.

This guide will be large. Refer to the **table of contents** to find what you are looking for.

Navigate to your folder and find this VPK file:
> Origin Games\Titanfall2\vpk\

Copy these file and paste them in an empty folder somewhere else:
* englishclient_frontend.bsp.pak000_dir.vpk
* client_frontend.bsp.pak000_000.vpk

You will need the Titanfall VPK Tool, the program which will allow you to open and repack Titanfall VPK files. [Here](https://github.com/Wanty5883/Titanfall2/wiki/General-Info)


# Unpacking
Now that these files have been backed up and everything installed. Navigate to your game folder and open this file:
> Origin Games\Titanfall2\vpk\englishclient_frontend.bsp.pak000_dir.vpk

[How to extract VPK's properly ?](https://github.com/Wanty5883/Titanfall2/wiki/General-Info#how-to-extract-vpks-properly-)


# Editing
To edit text, go to this location
>englishclient_frontend.bsp.pak000_dir.vpk\resource

To edit most of the text in the game, you need to edit r1 txt file. Depending of your set game language (in Origin) you have to edit the right r1 file. **e.g.** If your game language is english, then you edit the file *`r1_english.txt`*.

Open the file *`r1_english.txt`* and search for code block that are listed down bellow to the right text you want to edit.

Only edit the text on the right side, it's important that you leave the keys on the left side untouched. Once you have edited the messages to your liking, save and close the file.


## Titan
#### Titan eject message
The value *`COCKPIT_EJECT_PROMPT`* & *`COCKPIT_EJECT_CONFIRMED`* are the messages appearing on the Titan's main screen. The other ones are the message in the red bar bellow the main screen.

To edit titan ejecting message find the following code block
```
"COCKPIT_EJECT_PROMPT"                          "SELF_DESTRUCT:"
"COCKPIT_EJECT_CONFIRMED"                       "EJECTING"

"COCKPIT_EJECT_COMMON_0"                        "PILOT EJECTING"
"COCKPIT_EJECT_COMMON_1"                        "EJECT NOW EJECT"
"COCKPIT_EJECT_COMMON_2"                        "CORE BREAK IN PROGRESS"
"COCKPIT_EJECT_COMMON_3"                        "DESTRUCT SEQUENCE ENGAGED"
"COCKPIT_EJECT_COMMON_4"                        "EJECT-SYSTEM ENGAGED"
"COCKPIT_EJECT_COMMON_5"                        "PROTOCOL [03]"
// COCKPIT_EJECT_COMMON_COUNT = 6

"COCKPIT_EJECT_RARE_0"                          "It was fun."
"COCKPIT_EJECT_RARE_1"                          "Ain't over till it's over."
"COCKPIT_EJECT_RARE_2"                          "Until next time, then."
"COCKPIT_EJECT_RARE_3"                          "Second star to the right."
"COCKPIT_EJECT_RARE_4"                          "Go get 'em, tiger."
"COCKPIT_EJECT_RARE_5"                          "Make it so."
"COCKPIT_EJECT_RARE_6"                          "See you on the other side."
"COCKPIT_EJECT_RARE_7"                          "Wait for the wheel."
"COCKPIT_EJECT_RARE_8"                          "Do not throw your shot."
"COCKPIT_EJECT_RARE_9"                          "Drop and burn 'em up."
```

#### Titan HUD
Thoose value set the text that show up in middle of your screen. Not the one close to the core meter.
```
"HUD_EJECT"                                     "[Eject]"
"HUD_EJECT_NO_BRACKETS"                         "Eject"
"HUD_TITAN_READY"                               "TITAN READY"
"HUD_TITAN_READY_HINT"                          "%ability 1% Titanfall"
"HUD_TITAN_CORE_READY"                          "Titan Core Charged"
"HUD_TITAN_CORE_CHARGING"                       "Recharging Core"
"HUD_TITAN_BUILDING"                            "Building Titan"
"HUD_TITAN_DISEMBARK"                           "Hold %use% to disembark"
```


#### Titan core Meter
Thoose value set the text around the core meter.

It's important that you leave the values like *`%s1`*, *``1%$rui/hud/titan_core%`0+%s1`3%%`*, *`3%%`* untouched.
```
"CORE_READY"                                "CORE READY"
"CORE_ACTIVE"                               "CORE ACTIVE"
"CORE_EARNED_DELTA"                         "CORE +%s1`3%%"
"CORE_EARNED_AMOUNT"                        "CORE %s1`3%%"
"CORE_EARNED_DELTA_COMPACT"                 "`1%$rui/hud/titan_core%`0+%s1`3%%"
"CORE_EARNED_AMOUNT_COMPACT"                "`1%$rui/hud/titan_core%`0%s1`3%%"

"TITAN_READY"                                "TITAN READY"
"TITAN_EARNED_DELTA"                         "TITAN +%s1`3%%"
"TITAN_EARNED_AMOUNT"                        "TITAN %s1`3%%"
"TITAN_EARNED_DELTA_COMPACT"                 "`1%$rui/hud/titanfall_marker_arrow_progress%`0+%s1`3%%"
"TITAN_EARNED_AMOUNT_COMPACT"                "`1%$rui/hud/titanfall_marker_arrow_progress%`0%s1`3%%"
```


## Kill feed
Kill feed is the text zone where you see all the text in the down right of your screen.
#### Player connection
It's important that you leave the value *`%s1`* untouched.
```
"MP_PLAYER_CONNECTED"                          "%s1 has entered the game"
"MP_PLAYER_DISCONNECTED"                       "%s1 has left the game"
"MP_SOMEONE_DISCONNECTED"                      "A player has left the game"
```


#### Death types
```
"DEATH_BUBBLE_SHIELD"						     "Dome Shield"
"DEATH_BURN"								         "Burn"
"DEATH_CRUSHED"								       "Crushed"
"DEATH_INDOOR_INFERNO"						   "Burning Inferno"
"DEATH_ELECTROCUTION"						     "Electrocution"
"DEATH_SUICIDE_SPECTRE"						   "Tick Explosion"
"DEATH_STALKER_POWERSUPPLY"					 "Stalker Power Supply"
"DEATH_TITAN_EMP_FIELD"						   "Titan Electric Field"
"DEATH_DRONE_EXPLOSION"						   "Drone Explosion"
"DEATH_EVAC_DROPSHIP_EXPLOSION"			 "Dropship Explosion"
"DEATH_DROPPOD_CRUSH"						     "Droppod Crush"
"DEATH_ELECTRIC_SMOKE_SCREEN"				 "Electric Smoke Screen"
"DEATH_LASER_TRIPWIRE" 						   "Laser Tripwire"
"DEATH_SLOW_TRAP" 							     "Incendiary Trap"
"DEATH_TETHER_TRAP" 						     "Tether Trap"
"DEATH_FALL"								         "Fall"
"DEATH_SUBMERGED"							       "Submerged"
"DEATH_FLASH_SURGE"							     "Flash Surge"
"DEATH_HUMAN_EXECUTION"						   "Execution"
"DEATH_OUT_OF_BOUNDS"						     "Tried to Flee the Battle"
"DEATH_HUMAN_MELEE"							     "Jump Kick"
"DEATH_EVISCERATE"							     "Eviscerate"
"DEATH_SUPER_SPECTRE"						     "Reaper"
"DEATH_PROWLER_MELEE"						     "Prowler Attack"
"DEATH_ROCKET"								       "Rocket"
"DEATH_ROUND_END"							       "End of Round"
"DEATH_GRUNT_MELEE"							     "Melee"
"DEATH_AUTO_TITAN_MELEE"					   "Auto-Titan Melee"
"DEATH_SPECTRE_MELEE"						     "Spectre Melee"
"DEATH_SPLAT"						 		         "Environment Damage"
"DEATH_STEPPED_ON"							     "Stepped On"
"DEATH_SUICIDE"								       "Committed Suicide"
"DEATH_TEAM_CHANGE"							     "Team Change"
"DEATH_TITAN_EXECUTION"						   "Termination"
"DEATH_TITAN_EXPLOSION"					  	 "Titan Ejection Explosion"
"DEATH_TITAN_FALL"							     "Crushed by Titanfall"
"DEATH_REAPER_FALL"							     "Crushed by Reaper Warpfall"
"DEATH_ARC_BLAST"							       "Arc Blast"
"DEATH_TITAN_GRAPPLE"						     "Titan Grapple"
"DEATH_TITAN_HOT_DROP"						   "Titan Hot Drop"
"DEATH_TITAN_MELEE"							     "Titan Melee"
"DEATH_BERSERKER_MELEE"						   "Berserker Punch"
"DEATH_TITAN_RODEO"							     "Rodeo"
"DEATH_TURRET"								       "Turret"
"DEATH_TURRET_EXPLOSION"					   "Turret Explosion"
"DEATH_VORTEX_GRENADE"						   "Vortex Grenade"
"DEATH_WALL_SMASH"							     "Wall Smash"
"DEATH_NUCLEAR_CORE"						     "Nuclear Ejection"
"DEATH_NUCLEAR_TURRET"			   	 	 	 "Mega Turret Explosion"
"DEATH_GENERIC_KILLED"						   "Killed"
"DEATH_GENERIC_KILLED_LOWER_CASE"    "killed"
"DEATH_STICKY_EXPLOSIVE"					   "Sticky Explosive"
"DEATH_RODEO_EXECUTION"					 	   "Rodeo Execution"
"DEATH_SATELLITE_STRIKE"					   "Satellite Strike"
"DEATH_MELEE"								         "Melee"
"DEATH_SWORD"								         "Sword"
"DEATH_TITAN_SWORD"							     "Broadsword"
"DEATH_DEADLY_FOG"							     "Deadly Fog"
"DEATH_BLEEDOUT"							       "Bled Out"
```


## LSTAR
Down bellow, code block that set the text in the little LSTAR screen.
```
"LSTAR_AMPED"                                  "AMPED"
"LSTAR_COOLING"                                "COOLING"
"LSTAR_READY"                                  "READY"
"LSTAR_DANGER"                                 "DNGR"
"LSTAR_CAUTION"                                "caution"
"LSTAR_ERRBRK"                                 "ERRBRK"
"LSTAR_DEPLETE"                                "depleted"
```


##


# Repacking
[How to repack VPK files proprely ?](https://github.com/Wanty5883/Titanfall2/wiki/General-Info#how-to-repack-vpk-files-proprely-)

After following step by step the previous link

Rename pak000_000.vpk _to_ **client_frontend.bsp.pak000_000.vpk**

Rename pak000_dir.vpk _to_ **englishclient_frontend.bsp.pak000_dir.vpk**

Place both of the renamed files back into your game directory and then launch Titanfall 2. You should be able to see your new crosshair!

> Origin Games\Titanfall2\vpk\
