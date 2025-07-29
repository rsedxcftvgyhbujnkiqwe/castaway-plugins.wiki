<p align="center"><img src="https://wiki.teamfortress.com/w/images/b/bb/Quickplay.png" height="300"></p>

## Introduction
This page contains a list of console commands and variables that were once used by old Valve and community Quickplay servers. Note that this is compiled based from historical information available on the internet.

## Old Quickplay Console Commands and Settings

```
// Quickplay Pubs Console Commands:

// [Server level commands]
mp_maxrounds 0 								// Removes round limits that ends the match once reached.
mp_timelimit 45 							// Enables a 45-minute server time.
sv_vote_issue_changelevel_allowed 1 		// Should enable classic map voting system that takes place near the end of the server timer's expiration.
sv_vote_issue_extendlevel_allowed 1 		// Allows vote to be called to extend the server’s timer.

// [Team scrambling commands]
mp_scrambleteams_auto 1 					// Enables auto teamscramble.
mp_scrambleteams_auto_windifference 2 		// Automatically scramble the team if one team wins twice in a row.
sv_vote_issue_scramble_teams_allowed 1 		// Allows player's to call for a vote to scramble.
sv_vote_issue_scramble_teams_cooldown 1200	// Vote to scramble has a 20 minute (1200 seconds) cooldown to mitigate abuse.

// [Team selection commands]
mp_forceautoteam 0 							// Disables automatically assigning players to a team, allowing player's to freely choose their team.
mp_allowspectators 1 						// Allow player's to join team spectators.

// [Ad-hoc connections]
tf_mm_strict 0 								// Change "tf_mm_strict" value from 1 to 0, this will allow players to join Valve official servers via ad-hoc connections without having to force players to queue for games, and will also show Valve official servers on the community server browser list again.

// [Pre-round timer]
mp_waitingforplayers_time 30				// Reduces waiting for player's period from 150 seconds down to 30 seconds.

```

## See also
* [Castaway Server CVars](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Castaway-Server-CVars)
* [Beginner's Guide to Run Your Own Server & Useful Links](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Useful-Links-on-How-to-Run-TF2-Weapon-Reverts-in-Your-Own-Server)
* [Tips for Starting a New Community Server](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Tips-for-Starting-a-New-TF2-Community-Server)
* _[List of Team Fortress 2 console commands and variables (Valve Developer Wiki, external link)](https://developer.valvesoftware.com/wiki/List_of_Team_Fortress_2_console_commands_and_variables)_