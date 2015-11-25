What are **Normal mode** and **Lite mode**?

GamifiveSDK can be initialized in two different modes, normal and lite.


***

## Normal modde

**Normal mode** (or non-lite mode) shows a Game Over screen at the end of each session: it is therefore recommended for one-level based games. The Game Over screen allows the player to share the game on Facebook, add the game to his/her favourites and play again.

### Sessions in Normal mode

In Normal mode, sessions must be managed like this:

1. on game load, call GamifiveSDK.init (warning: this has nothing to do with starting a session, but you can't start a session if you didn't call init before)

2. when the player clicks on "play" button and the game actually starts: call GamifiveSDK.startSession

3. when the game stops (i.e. player dies, or he completes the game): call GamifiveSDK.endSession. This will show the GameOver screen and from there the player will be able to share the game on Facebook or restart playing.


***

## Lite mode

**Lite mode** is recommended for level-based games in which you don't want to interrupt the game experience between one level and another. You can therefore end a session without showing the Game Over screen so the game's flow won't be interrupted.

### Sessions in Lite mode for level-based games

For level-based games, in Lite mode, sessions must be managed like this:
1. on game load, call GamifiveSDK.init (warning: this has nothing to do with starting a session, but you can't start a session if you didn't call init before)

2. get the last level reached by the player, i.e: var lastLevel = GamifiveSDK.getConfig().user.level;

3. the player selects a level

4. when the level begins: call GamifiveSDK.startSession

5. when the level ends: call GamifiveSDK.endSession

6. after the level has ended, the player will be brought back to the level selection screen OR he will automatically go to the next level: continue from step #4.