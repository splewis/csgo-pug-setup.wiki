# Frequently Asked Questions

This page is meant for commonly asked questions that **aren't** answered in the [README](https://github.com/splewis/csgo-pug-setup/blob/master/README.md).

### I'm new to CS:GO servers - how do I install this?

It's quite easy. Here are the steps:

1. Stop your server
1. [Download](http://www.sourcemm.net/downloads) and [install](https://wiki.alliedmods.net/Installing_metamod:source) MetaMod:Source
1. [Download](http://www.sourcemod.net/downloads.php) and [install](https://wiki.alliedmods.net/Installing_sourcemod#Remote_Server) SourceMod
1. [Download](https://github.com/splewis/csgo-pug-setup/releases) and [install](https://github.com/splewis/csgo-pug-setup#installation) PugSetup
1. Start your server

A note: make sure you download the metamod/sourcemod binaries for the correct OS (generally Windows or Linux). If you don't know which OS your server has, typing ``status`` in console while on the game server will generally tell you what OS is has.

### How can I disable sourcemod entirely from my server?

If using one of the teams' servers for a league match (e.g. CEVO free, ESL tournaments) you often need to disable any 3rd party plugins on the servers. This includes sourcemod and metamod. One way of doing this is:

1. Stop your server
1. Go to the servers ``csgo`` directory
1. Rename the ``addons`` directory something else - like ``addons_``
1. Start your server

The server only loads 3rd party addons from directories named exactly ``addons``, so this will cause metamod and sourcemod to no load. When you're done you can do the same process and rename the folder back to ``addons`` and it will be enabled again.

### How do I change the game cvars (like roundtime)?

The plugin executes a "live config" when games start. The config executed is whatever the cvar ``sm_pugsetup_live_cfg`` is set to, and by default that is ``sourcemod/pugsetup/live.cfg``. Editing this file is the best place to change any settings.

Note that you can just use another config (e.g. cevo.cfg, or esl5on5.cfg), but I generally don't recommend doing this, especially if using knife rounds. The below section explains the issue.

There are thousands of server cvars in CS:GO, not every config sets every single one of them - therefore you should try to set only the ones you actually need to set. Keeping your live config small is in your best interest. 

Furthermore, very few cvars are changed across leagues/pug systems. Here are some common variances:

- ``mp_freezetime 12`` in Europe vs ``mp_freeztime 15`` elsewhere 


- ``mp_round_restart_delay 5`` in Europe vs ``mp_round_restart_delay 7`` elsewhere 

- 
MR6 overtime 
```
mp_overtime_maxrounds 6
mp_overtime_startmoney 10000
```

vs  MR10 overtime

```
mp_overtime_maxrounds 10
mp_overtime_startmoney 16000
```

- Valve Matchmaking timers 
```
mp_roundtime_defuse 2
mp_c4timer 45
```

vs (everything else) timers

```
mp_roundtime_defuse 1.75
mp_c4timer 35
```

### None of the players have guns after the knife round, how do I fix this?

First - realize there is a sequence of config files executed by the plugin during the warmup/live phases.

After the match is setup (i.e. someone does ``.setup``), the warmup config is executed. Then, once the match is ready, the live config is executed. However, when using a knife round, a 3rd config, ``cfg/sourcemod/pugsetup/knife.cfg`` is executed afterwards. This config makes the round longer and removes money/starting pistols. Once the knife round is over, the live config is executed again to reset the cvars the knife config set.

Therefore, you should make sure anything set by ``cfg/sourcemod/pugsetup/knife.cfg`` is being set back to its original value in your live config. Particularly, ``mp_maxmoney``, ``mp_ct_default_secondary``, and ``mp_t_default_secondary``.

### How do I make knife rounds taser+knife rounds?

Edit ``cfg/sourcemod/pugsetup/knife.cfg`` and uncomment the following lines (remove the //): 
```
mp_ct_default_melee "weapon_taser"
mp_t_default_melee "weapon_taser"
```

### How do I enable/disable overtime?

Inside your live config, which is in ``cfg/sourcemod/pugsetup/live.cfg`` by default, change the following cvars:
```
mp_overtime_enable 1 // set to 0 to disable overtime
mp_overtime_maxrounds 6  
mp_overtime_startmoney 10000 
```

### How do I change the maplist?

The maplist file used by the plugin is whatever the cvar ``sm_pugsetup_maplist`` is set to. By default, that is ``addons/sourcemod/pugsetup/configs/maps.txt``. Edit this file with a map on each line to add/remove maps.

Alternatively just use the ingame ``.addmap`` and ``.removemap`` commands. For example:
```
.addmap de_cbble
.removemap de_dust2
```

### How do I use workshop maps?

There are 2 ways:
- add the full workshop map file path to the maplist as described above (example: workshop/201811336/de_toscan)
- specify a workshop collection id for the cvar ``sm_pugsetup_maplist`` and install the [System2](https://forums.alliedmods.net/showthread.php?t=146019) extension, and that collection will be used as the maplist

### How do I display what maps players voted for?
This is a sourcemod setting with sourcemod's voting API, not anything specific to pugsetup.

Inside cfg/sourcemod/sourcemod.cfg, change``sm_vote_progress_chat 0`` to ``sm_vote_progress_chat 1``.

### How do I add custom commands (like .gaben to ready up)?

Add a new entry in ``addons/sourcemod/configs/pugsetup/chataliases.cfg``. For example:
```
"ChatAliases"
{
	".gaben"		"sm_ready"
}
```

Alternatively, just type this ingame: ``.addalias .gaben sm_ready``
