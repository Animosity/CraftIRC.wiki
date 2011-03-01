# Getting started with CraftIRC 2.x
**There are many exciting new changes found in CraftIRC 2.x, so let's get started.**

## config.yml ##
**The config.yml is the new CraftIRC.settings** and must be located in your server's `plugins/CraftIRC/` directory. The config.yml stores:

* Multiple IRC server settings (bot nickname, nickserv information, server on-connect commands etc)
* Multiple IRC channel settings (channel on-join commands, channel 'Tag', event relay options, etc)
* Custom formatting rules (change how chat/emote/join/quit/kick/ban/etc events appear on IRC, and in the game)
* Everything that is important!

You should be able to easily port your CraftIRC.settings options to this new style of configuration just by looking at the layout of it.

This style of configuration file is how most Bukkit plugins store their settings, and is in the syntactical format of YAML. YAML is whitespace dependent which means you may get a few parsing errors on server-startup the first time you configure this plugin. But, you can use a parser available @ [http://yaml-online-parser.appspot.com](http://yaml-online-parser.appspot.com) to help validate your configuration before trying to load it.

Once you've moved your settings to config.yml, you can delete CraftIRC.settings!
