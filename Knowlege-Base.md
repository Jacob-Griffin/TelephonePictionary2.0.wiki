Is the game doing something weird? Did it tell you to come here? This page should guide you through known issues and potential edge cases that may come up.

## "The round got stuck and told me to come here"

Rounds can get stuck for 2 reasons.
### 1. A player is tabbed away from the game

In this case, simply have them tab back to the game. It should then catch that the round is over, send whatever they have, and move on. If a player is "holding the round hostage" by intentionally not tabbing back, that is a personal issue to be worked out with them.

### 2. A player got disconnected or closed the window/tab

Here, there is a legitimate problem. How you handle it should depend on whether or not this player may come back soon.

#### Case: Player will not rejoin

At the moment, the only option for players that can't be back is to fill in for them. Someone on a **completely different device or browser** can fill in for them by just joining a game using their username (must be exact, might help to copy and paste) and the gameid, as long as they got properly disconnected and marked "missing". Playing 2 players from different tabs/windows of the same browser is problematic, and will mess up one of them. Please use a second browser or completely separate device if you plan on substituting for a player in a game you're already playing

#### Case: Player will be rejoining shortly

Whether it's from packet loss, an accidental tab closing, or a quickly fixable issue like router business, if a player is able to come back, then there is a clear protocol:

The host should:
- Add time to the round

The disconnected player should:
- Close the tab (if it's still open)
- Navigate to the home page
- "Join Game"

At this point, the browser *should* still be holding onto their data, and their rejoining data should autofill. If not, they should type in their username exactly as it was (might help if someone in game copies and sends it to them), and the game id. When rejoining the game, they should be back with almost, if not all the progress they made, but the exact time will *not* be made up. It is up to the host to readjust the time.

## "The round didn't move on, specifically for me"

This is only known to happen if you are done with a round, and the round finishes while you are not tabbed into the game window. This issue should be fixed since it re-syncs when you tab back in now, but I'll leave this here just in case. If the issue comes up, be absolutely sure that the round has moved on without you, and refresh if so.

## "My round data didn't get restored"

Most global/backup data uses the localStorage api, kind of like a cookie. If you clear your browser data, this data will also be lost. Similarly, if you play in an incognito window, all global data for this game will be lost if the window is closed.

## "The timer is being all weird and inaccurate"

The game's time awareness is based on the local computer's time. If you are out of sync with internet time, your timers will be all wrong. This is especially true if the out-of-sync player is the last one to submit in a round.

## "This documentation doesn't mention my issue, or is incorrect in some way"

If you made it this far, and haven't figured it out, or were here to provide more constructive ideas ("enhancements"), then you can [Submit an issue](https://github.com/Jacob-Griffin/TelephonePictionary2.0/issues/new), describing what I can do to improve the game or these docs. You must have a github account to submit an issue