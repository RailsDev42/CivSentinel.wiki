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

TODO: if you already have a bounty on someone and you use this command, the only thing that should happen is the bounty amount will be updated unless the bounty has already been claimed, in which case the system should reject the request.

### provide proof for your bounty

    proof <PlayerIGN> <link>

The link can be a link to either a reddit post or an imgur picture or album. Anything else will be rejected, for the browsing safety of the end user. If you attempt to subvert this in any way or link to unsuitable content, you will be banned, reported and banished to the Chinese Hell of everyone talking on their phones in the cinema. You may post an issue requesting a moderated site be added to this list and I'll consider it.

You can also use the proof link to link to a reddit post where you provide further useful information and terms of capture, such as 'payment will be made in instalments providing the bounty hunter keeps the criminal locked away in their own vault', for instance.

### Drop a bounty

    drop bounty <PlayerIGN>

Drops your bounty you placed on the player specified, effectively declaring the bounty invalid. This wipes the slate clean and forgives the player. Do not use this option after paying a bounty hunter for receipt of a pealed player, instead use 'jailed'.

### Claim capture of a player

    claim capture <PlayerIGN>

Claim capture of the player once you've pearled them. Claiming a bounty changes it's status from 'active' to 'claimed' for all bounties on the offender. However, this does *not* stop the snitch network from detecting criminals and bounty hunters are still within their rights to pearl a player who is registered as 'claimed' and running about in the overworld. **This is to stop criminals from claiming each other's bounties as a way to escape detection.** It should be assumed that the player has either escaped imprisonment or that the capture claim was fake. The responsibility lies with the criminal to **ensure all their claims are paid up before they're released.**

TODO: this command will also inform the claimants that the player has been pearled, making it easier for you to handle handing it over for your reward, organising extradition, etc.

## Claim ownership of a player's pearl

    jailed <PlayerIGN>

Closes your bounty for this player. Signifying that the player is locked in a vault. This only updates *your* bounty, so if the criminal escapes or leaves your custody and has other bounties in the 'claimed' state, they will still trigger snitch alerts on the bounty network.

## Releasing a player

    close <PlayerIGN>

Closes your bounty on this player but keeps the details on file for others to see. This player will not trigger any snitch alerts on the bounty network because of your bounty, but may do so if they have any other bounties on them that have yet to be closed or dropped.

You are encouraged to find out if other players would like to be paid reparations or sentence your captive before freeing them. You can do so via the search commands.

# Search commands

TODO

# Future imorovements

TODO: Moderation feature so slack channel mods can moderate bounties and ban players who abuse the system.

TODO: at some point, I will add a lookup feature so people can find out who jailed a player (in order to arrange a trial, pay reparations, bribe, etc).

TODO: eventually I may make the system let bounties expire (move from 'claimed to expired') after a player is caught, if nobody renews it. This may still trigger alerts but with a different message.

More to come.