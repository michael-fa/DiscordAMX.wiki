## Important Information / Warnings:

* Discord Channel, User, Role, Message or any other ID's, are usually 17-18 digits. Please keep in mind- there is ID handling for **GUILD** members (not users via DM) and guild's, making scripting somewhat easier.
<b>To be able to see the ID's inside your discord application, make sure you have [DEVELOPER MODE](https://discord.com/developers/docs/game-sdk/store) enabled! If a message is meant to go out 
* Everything is experimental and not guaranteed to work! Things can change completely or just slightly depending on how they work out.
* Member ID's and other (script-side) ID's start at 1 not 0!  0 = INVALID_USER, INVALID_TIMER, INVALID_EMBED...


### Advanced notice
Remove this if you prefer to take care of core includes your own, inside the shipped a_dcamx.inc file, which MAY cause problems if
you have your own setup. 
``
<br>#include <core> ``<br>
``#include <float>``<br>
``#include <string>``<br>
``#include <file>``<br>
``#include <time>``<br>
``#include <datagram>``<br>


## Navigation

 * Natives
   * [Natives - Core](https://github.com/michael-fa/DiscordAMX/wiki/Natives-(Core))
   * [Natives - Global](https://github.com/michael-fa/DiscordAMX/wiki/Natives-(Global))
   * [Natives - Members](https://github.com/michael-fa/DiscordAMX/wiki/Natives-(Members))
   * [Natives - Channels](https://github.com/michael-fa/DiscordAMX/wiki/Natives-(Channels))
   * [Natives - Embeds](https://github.com/michael-fa/DiscordAMX/wiki/Natives-(Embeds))
   * [Natives - Guilds](https://github.com/michael-fa/DiscordAMX/wiki/Natives-(Guilds))
   * [Natives - Reactions](https://github.com/michael-fa/DiscordAMX/wiki/Natives-(Reactions))
 * [Callbacks]()
 * [Definitions]()