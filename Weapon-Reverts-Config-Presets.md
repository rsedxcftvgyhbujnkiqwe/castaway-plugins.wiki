## Intro

In the repository, there is a directory (https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/tree/master/cfg) containing premade configuration file presets. 

These preset configs are there to help server owners set up what kind of weapon reverts they would like to have toggled in their own servers, also take note of the comments in the config files which might be important to you. 

## Usage

To use these weapon revert config files, simply copy these files to your server's tf/config folder, then choose a config file by typing `exec <config file name here>` (e.g. `exec reverts_bakugo_original.cfg`) in the console. If you do this method, do take note that the plugin will always reset and use the default reverts.cfg file. If you want the server to keep the config settings after every map change, copy the contents of your chosen config file into the `reverts.cfg` config folder so it automatically executes every time the server runs or changes maps.

Note that if you want to change your server's default reverts.cfg, it is a good idea to check `tf/cfg/sourcemod` and delete `reverts.cfg` every time you change your defaults. If you don't do this, the old previous reverts.cfg settings will persist despite your changes.

Make sure that whenever you toggle a weapon revert, it is good practice to run `changelevel <map>` to make sure the reverted weapons work properly, as well as prevent any potential bugs like the item descriptions not showing up properly. Some involved reverts might not work properly and might lag the server when changed.

## List of pre-made weapon revert configuration files

The directory contains premade cfgs that Castaway.tf uses, as well as other premade cfgs such as:

* **reverts.cfg** (config file currently used by Castaway.tf servers)
	- For those wishing to replicate the ruleset on the servers, use this. May not be fully up to date, but an attempt will be made to keep them up to date.
* **reverts_castaway.cfg**
	- A much more complete config file of the Castaway.tf weapon reverts rulesets, can be used as a starting template.
* **reverts_bakugo_original.cfg**
	- The original config file used by Bakugo's original Weapon Reverts plugin from which this plugin was derived from 
	- Source: https://forums.alliedmods.net/showthread.php?t=327281
* **reverts_disable_all.cfg**
	- Disables all weapon reverts. Can be used as a starting template, as well as for debugging purposes.
* **reverts_enable_all.cfg**
	- Enables all weapon reverts. Can be used as a starting template.
* **reverts_enable_itemsets.cfg**
	- Enables all item set reverts to their historically accurate versions as much as possible, which includes the pre-2013 item set bonuses and the pre-2013 item set weapon stats.
	- Not all item sets are present (such as the Tank Buster set for the Soldier and the Medieval Medic). This is because reverting their respective item set weapons are difficult to do. If you are good at writing SourceMod plugins, please help contribute!
	- The config file also contains comments on which weapons don't have a pre-2013 era weapon revert.
* **reverts_light.cfg**
	- Weapon reverts preset that 95% of all TF2 players would **likely** agree with (in my opinion, modify this as you wish).
	- Contains reverts such as that for the Bison and Pomson, but does not for the Ambassador and Sandman. The aim with this config is to attract newer TF2 players who've never experienced the old weapons.
* **reverts_medium.cfg**
	- Weapon reverts preset that 68% of all TF2 players would **likely** agree with (in my opinion, modify this as you wish).
	- Ambassador and Sandman are reverted in this config. Pre-2017 players are likely to be fine with this config.
	- See config file for the list of reverted weapons.
* **reverts_high.cfg**
	- An in-between of medium and powerful cfgs.
	- See config file for the list of reverted weapons.
* **reverts_powerful.cfg**
	- Weapon reverts preset that 50% of all TF2 players would **likely** agree with (in my opinion, modify this as you wish).
	- Weapons in the config are reverted to (arguably) their most powerful states they were in TF2 history.
		- For example, the Tomislav is reverted to release, +75% faster spinup time, no accuracy bonus
	- See config file for the full list of reverted weapons.
* **reverts_pregunmettle.cfg**
	- This config file is technically incomplete because there are some weapons that don't have pre-Gun Mettle era reverts yet.
	- Reverts weapons currently available in the plug-in to their pre-Gun Mettle versions as much as possible. The state that the weapons are reverted to is right before the Gun Mettle Update.
	- If there is no pre-Gun Mettle weapon revert available, the weapon revert is turned off unless noted.
	- For reverted weapons released after Jungle Inferno, they are left enabled (currently only 1 reverted weapon from Jungle Inferno).
	- There are a lot more weapons that aren't reverted to pre-Gun Mettle in this plugin. Use this config at your own discretion. If you would like to help contribute to the plugin by adding more weapon reverts, please do contribute.

## Recommendation on usage

Personally (MindfulProtons), I would suggest starting out with the reverts_castaway.cfg then editing out which weapons you would like to have reverted on your server, since the Castaway servers have used this cfg for a while. Do take note that the playerbase for Castaway servers tend to be players from early 2010s (around 2012), so the preferences may be skewed. Lots of experimentation and reception from your own playerbase is key to making sure the playerbase on your server is likes the weapon reverts in use.

## See also
* [Weapon Reverts Plugin Changelog](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Weapon-Reverts-Changelog)
* [Introduction to Weapon Reverts Plugin](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Weapon-Reverts-(reverts.sp))
* [Weapon Reverts List & Other Cvars](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Weapon-Revert-List) - Full detailed list of all weapon reverts available in the plugin, as well as linked historical references for each weapon.
* [Weapon Reverts Plugin Translators List](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Localization-Translation-Credits)
* [Tips for Starting a New Community Server](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Tips-for-Starting-a-New-TF2-Community-Server)
