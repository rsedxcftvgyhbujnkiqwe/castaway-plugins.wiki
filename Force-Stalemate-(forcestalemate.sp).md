<p align="center"><img src="https://wiki.teamfortress.com/w/images/b/b6/Suddendeath.png" height="400"></p>

## Purpose
[File can be found here](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/blob/master/scripting/forcestalemate.sp)

This plugin is a simple memory patch that serves one function - to force the stalemate condition upon map time limit end on maps that end immediately when the time runs out, in order to facilitate sudden death.

Gamemodes such as 5cp and ctf will end immediately when mp_timelimit runs out, either in a stalemate if the two teams are tied for rounds won, or a win if one team has more wins.

[Sudden Death](https://wiki.teamfortress.com/wiki/Sudden_Death) is a feature that replaces stalemates. It gives a short arena round as a tiebreaker. This works normally if teams are tied, however maps can end rather anticlimactically if one team is given the win in the middle of a round. Thus, this memory patch makes it so that if the time limit is actually reached, a sudden death round will always occur, to give the map a more engaging ending.

Sudden Death rounds can end in stalemates themselves, but this plugin does not touch that. This is a built in feature of sudden death that works fine and does not need updating.

> ### Contents
> * [Purpose](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Force-Stalemate-(forcestalemate.sp)#purpose)
> * [Why This Plugin is Used](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Force-Stalemate-(forcestalemate.sp)#why-this-plugin-is-used)
> * [Exceptions](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Force-Stalemate-(forcestalemate.sp)#exceptions)
> * [See also](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Force-Stalemate-(forcestalemate.sp)#see-also)

## Why This Plugin is Used
Normally, to activate Sudden Death in a server, the following commands are used:

* `mp_stalemate_enable 1` - This command activates sudden death, is on 0 by default. (default: 0)

* `mp_match_end_at_timelimit 1` - This command makes the map to end at the timelimit causing a normal stalemate or sudden death (depends on the previous command), is on 0 by default. This command does not seem to do anything. (default: 0)

* `mp_stalemate_timelimit [seconds]` - Sets the sudden death time limit in seconds (default: 240)


However, an issue pops up where Sudden Death only activates when the map timer runs out only if both teams have the same win scores, which is likely caused by `mp_match_end_at_timelimit` not working as intended.

This creates an anticlimactic result where Sudden Death does not activate if the team win scores are not tied resulting in the team with the bigger win score automatically winning. 

Because of the anticlimactic win result and by `mp_match_end_at_timelimit` not doing anything, this plug-in is used to essentially force Sudden Death mode regardless if the teams' win scores are tied or not, making maps have a more engaging conclusion. 

Sudden Death is present in Control Point (Attack/Defense, 5CP, 3CP), Capture the Flag, and Territorial Control maps. Payload and Payload Race maps does not have Sudden Death mode.

## Exceptions
Certain maps and gamemodes may not play nice with this plugin and will bug out. 

The plugin creates a file `forcestalemate_map_blacklist.txt` inside the `addons/sourcemod/configs` directory when it runs. To make a map exempt from this memory patch, simply add the full name of the map on a line in this file.

## See also
* [Castaway Server CVars](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Castaway-Server-CVars)
* [Introduction to Weapon Reverts Plugin](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Weapon-Reverts-(reverts.sp))