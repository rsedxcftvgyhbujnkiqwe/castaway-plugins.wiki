## Purpose
[Plugin file can be found here](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/blob/master/scripting/chat-adverts.sp)

This plugin serves as a generic solution to the problem of wanting to send occasional informational messages in chat based on a timer. It uses a config file which utilized crontab syntax to print messages on custom timers. This prevents needing to make complicated one-off solutions for time-based info messages, as it can all be handled in the config.

> ### Contents
> * [Purpose](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Chat-Adverts-(chat%E2%80%90adverts.sp)#purpose)
> * [Config Structure](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Chat-Adverts-(chat%E2%80%90adverts.sp)#config-structure)
> * [Internal Limits](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Chat-Adverts-(chat%E2%80%90adverts.sp)#internal-limits)

## Config Structure
A sample configuration file can be found [here](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/blob/master/configs/chatadverts.cfg), and the configuration file used by Castaway can be found [here](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/blob/master/configs/castaway_chatadverts.cfg).

You can use the sample configuration file to build your own config. The file should be placed in `addons/sourcemod/configs/chatadverts.cfg`.
### CustomColors
The `CustomColors` block allows you to define colors for morecolors so that you can use them in your messages.
```
Format:
"colorname"		"hex code"
```
`"colorname"` will be the name used within brackets when using your color.
### MessageGroups
The `MessageGroups` block is where you will be defining your message groups. Each group within `MessageGroups` shares a message pool, and a cron definition. 

If you want messages to run on different time schedules, you can create a separate message group for each message set. 
#### Groups
Groups can have any name, but it is suggested to give a descriptive name for your group for debugging purposes, as this name will show up in error logs if there are any errors in your configuration.

#### Cron Syntax
Crons are defined similar to Vixie cron syntax, but with slightly less features. Notably, specifying month by name is not supported.

Supported cron syntax:
```
*: *
a: 0, 5, 15, 30, etc.
a-b: 0-5, 10-20, 30-45, etc.
a/n: 0/5, 2/5, 3/4, etc.
*/n: */5, */10, */15, etc.
a-b/n: 0-5/3, 3-4/7, etc.
```

#### type
The `type` key specifies how messages in the group will be printed. 

- `sequential`: The first scheduled message will be the first in the group, then the second, etc., wrapping back to the start
- `random`: A random message from the group will be chosen each time. The same message can be picked multiple times in a row
- `pickrandom`: A random message from the group will be chosen each time. Each message must be chosen at least once before cycling

#### Messages
Messages are stored in a key value pair like so:
```
"messagekey"        "Hello, world!"
```
The message key can be anything, it is ignored. It can be used to organize or briefly describe the message if you prefer organization

### Example Configuration
This configuration is available in the repo as well, with slightly extended examples
```
"ChatAdverts"
{
	"CustomColors"
	{
		//All default morecolors colors are supported as well
		//"colorname"		"hex code"
		"purewhite"			"FFFFFF"
		"pureblack"         "000000"
	}

	"MessageGroups"
	{
		//Group names can be anything
		"Default"
		{
			//Supported crontab syntax: a, a-b, a-b/n, a/n, *, */n
			"minute"        "*/5"
			"hour"          "*"
			"dayofweek"     "*"
			"dayofmonth"    "*"
			"month"         "*"
			//Type can be any of: sequential, random, pickrandom
			"type"          "sequential"

			"Messages"
			{
				//Message keys can be anything, they are ignored
				"helpmsg" 		"Type !help for a list of {purewhite}commands"
				"helloworld"	"{pureblack}Hello, world!"
				"0"				"A Message"
			}
		}
}
```
## Internal Limits
#### Group/Message count
There is a default limit of 64 groups, 128 messages per group, and 256 characters per message. These limits can be updated via the #defines at the top of the plugin code when compiling. The 256 character limit is inherent to the game, and increasing it would have no effect.
#### Far out scheduled crons
When the plugin loads, it will only load crons that can be run within the next 7 days. 

If you have crons scheduled to run only during certain days of the year/month, you will need to either reload the plugin, or fire the `sm_chatadverts_reload` command via console within a 7 day window in order to have them be scheduled. 

Restarting your server at least once a week will solve this problem, and frequent restarts is a practice server owners should be performing anyways.