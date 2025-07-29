<p align="center"><img src="https://wiki.teamfortress.com/w/images/archive/0/01/20160521200613%21Developer_Console.png" height="256"></p>

## Purpose
This page aims to provide a list of useful cvars implemented by castaway.tf, in hopes of providing a jump start to those interested in running their own servers.

For simplicity, only notable cvars or ones different from the default are mentioned.

> ### Contents
> * [Custom Content](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Castaway-Server-CVars#custom-content)
> * [Server Ruleset](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Castaway-Server-CVars#server-ruleset)
> * [Voting](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Castaway-Server-CVars#voting)
> * [SourceTV](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Castaway-Server-CVars#sourcetv)
> * [Miscellaneous](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Castaway-Server-CVars#miscellaneous)
> * [See also](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Castaway-Server-CVars#see-also)

## Custom Content
`sv_pure 0` - Allows users to use clientside mods to replace materials/sounds

`sv_allowupload 1` - Allows sprays to be uploaded to the server, so they can be distributed to other users for viewing

`sv_allowdownload 1` - Allows clients to download custom content from the server, such as sprays, materials, or maps

`sv_downloadurl "http://yourfdlwebsite.com/tf"` - Your FDL site where clients can download custom content from instead of the server (faster). Custom maps should be stored in an fdl site

## Server Ruleset
`mp_autoteambalance 1` - Turns on autobalance

`mp_teams_unbalance_limit 1` - Teams can have at most one more player than the other team. Above this, autobalance kicks in, and players cannot swap to the larger sized team

`mp_timelimit 45` - Sets the map time limit to 45 minutes

`mp_winlimit 0` - Sets the map win limit to zero, so the map only ends after the time limit

`mp_scrambleteams_auto_windifference 2` - Auto scramble the teams if one team has won 2 consecutive rounds

`mp_stalemate_enable 1` - Enables sudden death

`mp_match_end_at_timelimit 0` - Doesn't seem to do anything? Related to sudden death potentially.

`mp_stalemate_timelimit 300` - Sets the sudden death time limit to 5 minutes

`sv_alltalk 1` - Voice chat can be heard by both teams

`tf_damage_disablespread 1` - Random damage spread off

`tf_weapon_criticals 1` - Random crits on

`tf_use_fixed_weaponspreads 0` - Random bullet spread on

`tf_preround_push_from_damage_enable 1` - Allow players to move themselves during the pre-round freeze time using explosive damage

`tf_arena_use_queue 0` - Allows players to change teams in arena, prevents players from sitting out rounds with unbalanced teams. Disables arena autoscrambling

`tf_arena_first_blood 1` - Enables first blood for arena

`tf_arena_max_streak 2` - Does nothing since use_queue is set to 0, would otherwise autoscramble after 2 consecutive wins

`tf_arena_override_team_size 16` - Does nothing, would allow teams of 16 if use_queue was set to 1

## Voting
`sv_allow_votes 1` - Allows players to vote

`sv_vote_issue_kick_allowed 1` - Allows players to call kick votes

`sv_vote_issue_scramble_teams_allowed 0` - Disables the built in scramble voting, since it's handled by a plugin

`sv_vote_issue_nextlevel_allowed 0` - Disables the built in next level voting, since it's handled by a plugin

`sv_vote_issue_changelevel_allowed 0` - Disables the built in change level voting, since it's handled by a plugin

`sv_vote_issue_extendlevel_allowed 0` - Disables the built in extend level voting, since it's handled by a plugin

`sv_vote_holder_may_vote_no 1` - Allows the vote holder to vote no for their own votes

`sv_vote_kick_ban_duration 60` - Players cannot join the server for 60 minutes if they have been vote kicked

`sv_vote_allow_spectators 0` - Spectators cannot vote

## SourceTV
`tv_enable 1` - Enables SourceTV

`tv_autorecord 1` - Automatically records demos of all matches

`tv_maxclients 0` - Prevents players from watching the server using SourceTV, since a single server usually can't handle multiple viewers and would require `tv_relay` to work properly

## Miscellaneous
`mp_idledealmethod 2` - Causes idle players to be kicked from the game immediately

`mp_idlemaxtime 5` - Players can idle for 5 minutes before being kicked. If they are tabbed out, this time is much shorter, closer to 2 minutes, and is not configurable.

`tf_spawn_glows_duration 0` - Disables spawn glowing on respawn (this might be clientside only?)

`tf_allow_taunt_switch 1` - Reintroduces a small bug that allows players to swap weapons for a brief time after taunting, causes visual bugs

`tf_allow_sliding_taunt 1` - Doesn't work - should enable a feature that allows players to slide a bit if they start taunting while moving

`tf_halloween_allow_truce_during_boss_event 0` - Doesn't work, should disable truces

`net_chan_limit_msec 250` - Useful for StAC, mostly prevents players with bad connections from being dropped

`sm_cvar tf_max_voice_speak_delay 0.30` - Sourcemod only, lowers the voice command delay to the built in limit

## See also
* [Force Stalemate (forcestalemate.sp)](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Force-Stalemate-(forcestalemate.sp))
* [Introduction to Weapon Reverts Plugin](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Weapon-Reverts-(reverts.sp))
* [Beginner's Guide to Run Your Own Server & Useful Links](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Useful-Links-on-How-to-Run-TF2-Weapon-Reverts-in-Your-Own-Server)
* [Tips for Starting a New Community Server](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Tips-for-Starting-a-New-TF2-Community-Server)
* [Old Quickplay Public Server Console Commands](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Old-Quickplay-Public-Server-Console-Commands)
* _[List of Team Fortress 2 console commands and variables (Valve Developer Wiki, external link)](https://developer.valvesoftware.com/wiki/List_of_Team_Fortress_2_console_commands_and_variables)_
* _[Castaway Server Mapcycle (external link)](https://castaway.tf/tf/mapcycle.txt)_
