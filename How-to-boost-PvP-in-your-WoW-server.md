# Introduction

[Battlegrounds](http://wowwiki.wikia.com/wiki/Battleground) are one of the funniest things of World of Warcraft. One of the reasons I've created the [PvPstats system](https://github.com/ShinDarth/PvPstats) was to enhance them by adding an extra level of competition, giving players one more reason to queue for BG and increase the amount of games of the server.

If you're reading this you are probably using the PvPstats already, but there are a list of extra things that you can do in your private server to give PvP an extra boost. Everything listed here is merely the outcome of my **personal experience**.

### Who am I

As a **player**, I started playing WoW in 2006 with the Classic edition, then I played TBC and WOTLK too. I've always played in private servers.

As a **private server administrator/collaborator**, I started with my little home-made private server a couple of years later. Afterwards I collaborated with medium/big size international servers like [GamingConsortium](https://twitter.com/gcwow) and administered small/medium national servers like [AzerothShard](https://azerothshard.org/).

As a **developer**, I've always tried to contribute to the open source projects related with the WoW emulation, starting back in the days with the old _MaNGOS_ and then moving to [TrinityCore](https://www.trinitycore.org/) later on. In more recent times, I've contributed to the launch of [AzerothCore](http://www.azerothcore.org/).

I've developed PvPstats as part of my [Master's Degree thesis](https://community.trinitycore.org/topic/13025-just-thank-you-wow-emulation/) (delivered in 2016) and observed its impact on [several private servers](http://shinworld.altervista.org/PvPstats/) of different sizes and nationalities.

### Who is this guide for

This guide is for administrator of WoW private servers of all sizes. Most of them are currently using WOTLK expansions, but generally my suggestions should be applicable to other expansions too.

Most of my suggestions listed below **do not require much effort to be introduced**. This is it: in my experience I've noticed that there are some very easy but important things to be done in a private server that would make the PvP experience much better... if only the server administrator had thought about it.

# How to increase the amount of Battlegrounds

## 1) Use a Team-queue Announcer

In 2015 I've created a simple mechanism to globally announce to your players whenever a faction is ready to join a battleground for a specific level bracket. So whenever the MinPlayersPerTeam is reached to start a BG, a global announcement text will be displayed, like:

> [BG Queue Announcer]: [10-19] Alliance is ready to start Warsong Gulch

or:

> [BG Queue Announcer]: [80] Horde is ready to start Random battleground

and so on.

The implementation is available [**here**](https://github.com/ShinDarth/TrinityCore/commit/b9a88638ca0037ec7a1e15aa604ffd2b817cefa4). By default it excludes the level 80 to avoid too much spam, but you might want to remove this limitation for very small  servers (to do so, just remove the ` && q_min_level != 80` part in the outermost `if` condition).

## 2) Enable the Battleground.QueueAnnouncer

I bet you did it already, but if you didn't, open your [worldserver.conf](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/worldserver/worldserver.conf.dist) and set:

`Battleground.QueueAnnouncer.Enable = 1`

It's nice for players to see how many other players they need to start a BG, so they can talk to each other and call more people.

## 3) Don't wait for level 80 to join BGs

Don't make your players wait until level 80 (or whatever is the maximum level of your expansion), PvP until level 79 matters too!

It is very common for small and medium size private servers to have zero or very little activity in Battlegrounds of brackets prior to 80 (10-19, 20-29, etc...). The good news is, this can be changed with some little efforts. Keep reading.

### Change the MinPlayersPerTeam default value of Battlegrounds

Trust me, a **Warsong Gulch** is fun even with 2 vs 2 players. Once it's started, it's even easier that more players will join. Then of course, the more the merrier. It is **crucial** to change this limit if you want to see people joining Battlegrounds at the earliest levels (10-19), since it's the only one they can join. There is another good reason to do it: people at level 80 might not always have the numbers to start a Random Battleground (for example in late night hours or in very small servers). Just do your players a favour and do it: **set _MinPlayersPerTeam_ of Warsong Gulch to 2**.

**Arathi Basin** and **Eye of The Storm** can have their _MinPlayersPerTeam_ set to **4 or 3**. Isn't boring to play an Arathi Basin in 3 vs 3? Probably it is. But keep in mind that if you have 3 players per faction waiting in the queue for the BG to start, they might get bored and leave the queue to do something else or even go offline. So when other players will queue, they will not reach the right number too. On the other hand, if the BG starts at 3vs3, they will stay there and more players will most likely join them soon.

You probably want to set the _MinPlayersPerTeam_ value of the **Random Battleground** the same as the one you set for Arathi Basin and Eye of The Storm. According to my experience, the best value is probably **between 3 and 5** (depends on the server population).

In order to change those limitations, edit the [battleground_template](https://trinitycore.atlassian.net/wiki/spaces/tc/pages/2129945/battleground+template335) table of your _world_ database.

### Allow your players to gain exp doing BGs

WoW has been around for a while already, and veteran players will already know too well most of the quests around there. They will get bored to do the same things over and over. So why not allowing them to gain experience by fighting in the Battlegrounds?

What you need to do is firstly edit your **worldserver.conf** and enable the XP for kills in BGs:

`Battleground.GiveXPForKills = 1`

Also, ideally you want to allow the players to gain exp in the BG with the same (or higher) speed that they would do by doing simple quests. Keeping in mind that when you kill someone in BG, the exp is divided with all your team players that are around you when the kill occurs, you need to set this value very high.

In your **worldserver.conf** change the `Rate.XP.BattlegroundKill` value to the preferred value. If in your server your normal exp rate is 1x or 2x, you probably want to set the `Rate.XP.BattlegroundKill` somewhere around 30x. I know it sounds too much: it is not.

`Rate.XP.BattlegroundKill = 30`

You want your 10-79 players to crave for BGs, and you don't want them to think like _"I would exp faster with quests rather than doing BGs"_.

TO BE CONTINUED...