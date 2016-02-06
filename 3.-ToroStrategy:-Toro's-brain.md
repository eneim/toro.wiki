# ToroStrategy (see [ToroStrategy.java](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/ToroStrategy.java))

**TL,DR**: **Toro** asks **ToroStrategy** to decide best player to start playing. **Toro** comes with 4 optimized built-in Strategies, but User can implement her own.

### Concept: 

**Toro** helps user to decide when to start her Player by providing **ToroStrategy**. A ToroStrategy will decide whether it allows a Player to player or not (despite of the Player's will). **Toro** ask **ToroStrategy** if it allows a specific Player to play inside its parent View by calling ```ToroStrategy#allowsToPlay(Player player, ViewParent parent)```. Furthermore, when a parent View holds many playable Children (called **Candidates**), **Toro** asks **ToroStrategy** to call ```ToroStrategy#findBestPlayer(List<ToroPlayer>)``` to get the best one to start playing.

### Built-in Strategies (see [Toro$Strategies](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/Toro.java#L516))

- **MOST_VISIBLE_TOP_DOWN** (This is **Toro**'s default playing Strategy.): in the list of Candidates, this Strategy sort them in the increasing order (result from ``ToroPlayer#getPlayOrder()``), and then ask for the Best visibility candidate (results of ```ToroPlayer#visibleAreaOffset```) and chose the first one, despite the current player is playing or not.

- **MOST_VISIBLE_TOP_DOWN_KEEP_LAST**: same with **MOST_VISIBLE_TOP_DOWN**, but after finding the best candidate, if current Player is playing (``ToroPlayer#isPlaying()`` returns **true**), this Strategy allow that player to keep playing, and ignore the candidate.

- **FIRST_PLAYABLE_TOP_DOWN**: this Strategy scan though the list of candidate, sorted by their play order, then select the first Playable candidate, despite of its visibility and current player's playing status (i.e even if it is not the most visible candidate, as long as it [wants to play](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/ToroPlayer.java#L40) and [be able to play](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/ToroPlayer.java#L47), it is selected).

- **FIRST_PLAYABLE_TOP_DOWN_KEEP_LAST**: the same result with **FIRST_PLAYABLE_TOP_DOWN**. But if current player is still playing, ignore this result and let the current player keep playing.

### Customise a Strategy

- Simply implement ```ToroStrategy``` interface and provide expected result.

- **!IMPORTANT**: at the moment, [```ToroStrategy#allowsImmediateReplay()```](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/ToroStrategy.java#L52) is not being used. This method is suppose to tell if a Player is allowed to resume right after it stop playing or not. There's still not a good reason and implementation for it, so just hang on.