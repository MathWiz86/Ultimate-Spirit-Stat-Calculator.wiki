Player Stats are handled via the PlayerStat class, in 'PlayerStats.cs'.

## PlayerStat API

PlayerStats have some default data to determine how they display.

* PlayerStatType
  * Enum - StatType. Determines how the stat is displayed.
    * Comparison - Compares a value between all players.
    * Single - Has one shared value between all players.
* IsHighestValueBest
  * Bool. If true, the highest value is highlighted.
* Title
  * The name of the stat. Set this in the constructor.

There is one key methods you may need to override: `IsValidStat()`. This simply determines if the stat should even be used.

The basic PlayerStat class should not be directly inherited unless you specifically need that level of granularity. If so, there are two more key methods.
* `TallyStat()` handles the actual calculation of all stats and values.
* `GetPlayerResult(int playerIndex)` gets the result value for the given player.

To create a custom stat, you should inherit one of two types:
* `PlayerStat<TExtraData>`
  * A basic stat, which handles tallying through all players to get data. `TExtraData` is a useful helper value if you need more data for your calculation. This is part of the `PlayerStatTally<TExtraData>` helper class.
  * _results
  * Dictionary of Int to PlayerStatTally<TExtraData>. This has all the results for all players, though you can also use index -1 for shared data (for Single types). The key is the player index. The PlayerStatTally contains that player's result and the extra data you need. If you don't need extra data, just use `int` and ignore it.
  * _filter
     * A PlayerStatFilter for dtermining how the stat should gather proper values.
  * `OnInitializeStat()` - Override if you need extra cleanup on the stat.
  * `IsBattleApplicable(BattleEntry entry, SpiritData spiritData)` - Override to determine if the battle can be considered for the stat. By default, it checks the filter for if the entry is valid.
  * `OnTallyStat()` - Tallys all the stats. Not really necessary to override unless you need the granularity. Simply calls into `TallyBattle`.
  * `FianlizeStatResult(int playerIndex, PlayerStatTally<TExtraData> tallyData)` - Finalizes the result value and text of the player's data.
  * `UpdateStat(int playerIndex, string battleName, SpiritData spiritData, BattleEntry battleEntry, PlayerStatTally<TExtraData> tallyData)` - Updates the stat for the given player. Get what info you need from the entry or metadata and append it to the tally here.

* `PlayerStatCommonality<TKey, TExtraData>`
  * Inherits `PlayerStat<TExtraData>`. Useful for finding the most or least common value of something, such as most common found ability.
  * TKey - The type of the value being found. For example, finding the most common ability is a string.
  * _showMostCommon
    * Bool. If true, the most common value is found. Otherwise, the least common value is found.
  * _minCount
    * Int. The minimum number of values needed to be found to be considered for the result. Useful if there's way too many of a certain value, such as the number of rare 1-time abilities.
  * _rank
    * Int. The rank of the result to return. 1st most common, 2nd most common, etc.
  * `GetCommonalityFilterKey(BattleEntry battleEntry, SpiritData spiritData)` - Gets the key being found from the data. Used for commonality filters.
  * `GetCommonalityValues(int playerIndex, string battleName, BattleEntry battleEntry, SpiritData spiritData, out TKey key, out int addition) - Gets the value of the commonality being searched for, returning the found key and how much of the key was found.

## Filter API

To allow further granularity in stat tracking, you can use a PlayerStatFilter to separate out battles. Inherit this class for your own custom filters, and override `IsBattleValid`.

Alternatively, there are two prebuilt filters you can use.
* PlayerStatCommonFilter allows filtering the BattleType, SpiritAffinity, and SpiritType.
* PlayerStatCommonalityFilter is for a PlayerStatCommonality, and also takes in key values to not allow. PlayerStatCommonality handles setting `GetCommonalityFilterKey` so that the filter can get the right value.

## Displaying New Stats

Once you're ready to display your new stat, go to CalculatorDisplayedStats.cs. In the CalculatorDisplayedStats class, you have several common filters that you can use as you need. Construct your new stat in the _playerStats list, along with any variants you want with filters. Use a PlayerStatDivider to create blank spaces.