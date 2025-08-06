## Purpose
This page are for simple plugins that do not really need their own dedicated Wiki page.

> ### Contents
> - [Purpose](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Miscellaneous-Plugins#purpose)
> - [Miscellaneous Plugins](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Miscellaneous-Plugins)
>     - [changelevel.sp](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Miscellaneous-Plugins#changelevelsp)
>     - [chat-adverts.sp](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Miscellaneous-Plugins#chat-advertssp)
>     - [disablesoul.sp](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Miscellaneous-Plugins#disablesoulsp)
>     - [teamcatch.sp](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Miscellaneous-Plugins#teamcatchsp)
>     - [webshortcuts.sp](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Miscellaneous-Plugins#webshortcutssp)
> - [See also](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Miscellaneous-Plugins#see-also)

## Miscellaneous Plugins
### [changelevel.sp](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/blob/master/scripting/changelevel.sp)
This small plugin fixes SourceTV from crashing on server start. It does this by getting the current map then forcing the server to change to that same map.

### [chat-adverts.sp](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/blob/master/scripting/chat-adverts.sp)
A simple tiny plugin for posting Castaway.tf chat messages and advertisements on a timer. This plugin works by consecutively printing colored chat messages on a timed interval. It also prints out Castaway.tf birthday chat messages every June 11 to June 20 for every round start. Note that this plugin requires MoreColors plugin to work.

### [disablesoul.sp](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/blob/master/scripting/disablesoul.sp)
This plugin simply disables Halloween souls. You should probably disable this plugin every October.

### [teamcatch.sp](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/blob/master/scripting/teamcatch.sp)
This corrects the unassigned/spectate glitch when players join a team simultaneously. Sometimes, players would get stuck in spectator mode even if they try to join a team, which this plugin fixes.

### [webshortcuts.sp](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/blob/master/scripting/webshortcuts.sp)
This is an [extremely old plugin from 2007](https://forums.alliedmods.net/showthread.php?t=58668) which somehow still works. Basically, it allows users to open up a web page using the in-game browser whenever `cl_disablehtmlmotd` is set to 0. From the plugin author: "This plugin allows players to access certain websites specified by the server administrator through a keyword or chat trigger. This plugin acts much like Mani's webshortcutlist.txt, with the main difference being the ability to specify a title for the VGUI panel."

## See also
- [Castaway Server CVars](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Castaway-Server-CVars)
- [Old Quickplay Public Server Console Commands](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Old-Quickplay-Public-Server-Console-Commands)
- [_SourceMod Plugins Searcher (external link)_](https://sourcemod.net/plugins.php)
