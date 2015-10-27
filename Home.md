# CivSentinel
Place bounties and find criminals in CivCraft

## Terms of use:

You agree not to abuse this system, attempt to hack, overload or generally disrupt it. You agree not to post filthy scat as bounty evidence. You agree not to be a dick. You understand that being a dick will result in being banned from the service, a bounty being placed and your head and possibly having the incident referred to the CivCraft mods if any breach of the CivCraft TOS are made. You understand and accept that I (as the author and admin) will be the sole judge and jury of what constitutes 'being a dick'. This software is provided free and as-is, please respect that. You are of course, totally free to take this software, clone it and reuse it, providing you adhere to the terms of the MIT licence within.

## Commands and usage

Begin by starting a private message session with the bot

    /pm LeopoldStarch

You can then manage your bounties or query bounties.

LeopoldStarch will also message the Western Empire slack chat with snitch alerts relating to any wanted criminals who trigger snitches to groups that Leopold has been added as a member to. Snitch alerts in the slack chat will be obfuscated to a sufficient degree to make their location hard enough to determine but to pin down the location of a criminal within viewing distance. The delivery of the message will also be delayed, randomly to assist with this.

### Place a bounty

    <amount>d bounty <PlayerIGN>

Places a diamond bounty on the specified player. Note that the d is mandatory (only diamonds are accepted), altough the amount can be zero.

Examples:

    10d bounty ttk2
    0d bounty PappaPound

### Drop a bounty

    drop bounty <PlayerIGN>

Drops the bounty you placed on the player specified.

### Claim capture of a player

    claim capture <PlayerIGN>

Claim capture of the player once you've pearled them. Claiming a bounty changes it's status from 'active' to 'claimed'. This does not stop the snitch network from detecting criminals and bounty hunters are still within their rights to pearl a player who is registered as 'claimed' and running about in the overworld (it should be assumed that the player has either escaped imprisonment or that the claim was false).

TODO: eventually the system will let bounties expire after a player is caught, after a period of time if nobody renews it.

TODO: this command will also inform the claimants that the player has been pearled, making it easier for you to handle handing it over for your reward.


More to come.


