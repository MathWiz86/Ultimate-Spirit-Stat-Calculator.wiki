## Save Data Anatomy

<picture>
 <img alt="A screenshot snippet of a save data json file. It shows the data stored in it, such as the last added battle, save version, settings, and entries." src="images/wiki_savedata_snippet0.jpg" align="Right">
</picture>

All save data and setting files are stored as .json files. If you need to make external changes, it is easiest to do in text editors like Notepad++. Save data contains multiple pieces of information. This is the 'CalculatorSaveData' serializable class.

* lastAddedBattle
  * String. The name of the battle last added to the data. Only useful for reference between breaks.
* _saveVersion
  * Int. Determines what version of the calculator was used to create the data. Useful for creating legacy data upgraders (Advanced users only).
* _settings
  * Serializable Class - SaveDataSettings. The basic settings pertaining to just this save file.
  * players
    * Array of Strings. The names of the players, in order of their index. It is **NOT** recommended to change the order of players! Only edit this if you need to fix typos!
* _battleEntries
  * Dictionary of String to Struct. This contains every battle entry added to the data.
  * Key: String. Lower case, sanitized name of the battle.
  * Value: Struct - BattleEntry. Battle Entry data.
    * type
      * Int (Enum - BattleType). The BattleType of the entry.
      * 0 - Spirit
      * 1 - Fighter
      * 2 - Boss
    * winningPlayer
      * Int. The index of the winning player. Matches their placement in the 'players' array in the _settings struct.
    * isBattleShared
      * Bool. Whether or not _sharedPlayerData is used for stat tracking.
    * _playerData
      * Dictionary of Int to Struct. This contains each player's battle data for this entry.
      * Key: Int. The index of the player.
      * Value: Struct - BattlePlayerData. Battle data for the player.
        * losses
          * Int. The number of times the player lost the battle.
    * _sharedPlayerData
      * Struct - BattlePlayerData. Shared data used if the battle is a shared battle. Same as the values in _playerData

<br clear="Right"/>

## Save Data Settings

<picture>
 <img alt="A screenshot snippet of the calc_data_settings.json file. It shows the data stored in it, such as the default save data settings and boss list." src="images/wiki_savesettings_snippet0.jpg" align="Right">
</picture>

The default settings used by the Create Save menu are stored in '_data/calc_data_settings.json'. If this file does not exist, a new one is generated upon loading the calculator. You can then edit this file to change the default settings displayed when creating new save data. This is the 'DefaultSaveCreationSettings' serializable class.

* defaultSettings
  * Serializable Class - SaveDataSettings. The default settings to apply to each individual save data file. You can set the default players here, for instance.
* bosses
  * Array of Strings. The names of bosses to populate with certain presets. The default list can be found in SaveDataManager.cs. This is the list of all bosses in World of Light, as split up in the original Let's Play.

<br clear="Right"/>