## Spirit Metadata and Updating Metadata

A lot of stats in the calculator, along with the presets, rely on metadata obtained from the [Super Smash Bros. Wiki](https://www.ssbwiki.com/). This allows the calculator to know what spirits belong to what battle types, their stats, and other metadata. Metadata is stored in three files found in the '_data/_spirit/' directory. These are stored as text files, and are obtained straight from the source code for the relative wiki pages. Then, the calculator parses this code exactly as written to find the right metadata. **As such, it is important that data is copied exactly as it is written, and exactly how instructed for each file.**

**AS OF SEPTEMBER 02, 2024, THE METADATA IS UP TO DATE TO SPIRIT #1528: Wonder Flower & Talking Flower**

Here is an example of how a metadata file looks.
<picture>
 <img alt="A snippet of the 'calc_metadata_spirit_battle.txt' file, showing the markdown table copied from SmashWiki." src="images/wiki_metadata_spiritbattle.jpg">
</picture>

If your metadata is corrupted, you can obtain fresh data either by creating it yourself, or downloading the '_data_default.zip' file on the Releases page, and move the contents to your '_data' folder.

Below, each metadata section will show a screenshot of where to obtain the table from, and highlight where to begin copying.
Once again, thank you to the team and contributers at Smash Wiki for obtaining this information and making it public!

### Spirit Info Metadata
File: calc_metadata_spirit_info.txt<br/>
Source Page: https://www.ssbwiki.com/List_of_spirits_(complete_list)<br/>
Parsing Methods: SaveDataManager::CompileInfoSpiritData and SaveDataManager::GenerateSpiritDataFromInfoLine

This metadata contains the basic stat information of each spirit, along with where the spirit can be found. The entire table is copied, and the calculator parses through which spirits are obtained in Spirit Board or World of Light. Other spirits are discarded and not collected, as they would not have any valuable stats.

To update this file, go to the source page. Click the 'Edit' button next to the 'List of Spirits' header. Begin copying from the first '|-' after all font stylings, or simply start from the Mario Fighter Spirit line. Continue copying until you reach the '|}' line just before '<references>'. Paste this into the metadata file and save.

<picture>
 <img alt="The 'Editing List of Spirits (complete list)(section)' page on Smash Wiki. Highlighting beings just after the style font lines." src="images/wiki_metadata_spiritinfo_ssbwiki.jpg">
</picture>

### Spirit Battle Metadata
File: calc_metadata_spirit_battle.txt<br/>
Source Page: https://www.ssbwiki.com/List_of_spirits_(disambiguation) and all appropriate sub-pages per series.<br/>
Parsing Methods: SaveDataManager::CompileBattleSpiritData

This metadata contains the battle information for every spirit battle, such as power level and affinity. While the default calculator does not obtain it, the metadata also contains the stage and fighters present.

To update this file, go to the source page. In the large table, go to every series's 'List of Spirits' sub-page. Each of these pages has a 'Spirit Battles' section. Click the 'Edit' button next to the 'Spirit Battles' header. Begin copying from the first '|-' after the 'SpiritBattleHeader' line. Continue to the very end of the section, where the last line is usually '|}'. Paste this into the metadata file, appending each series one after another in the same file. Save the data after each append.

<picture>
 <img alt="The 'Editing List of spirits (Pokemon) (section)' page on Smash Wiki. Highlighting beings just after the 'SpiritBattleHeader' line." src="images/wiki_metadata_spiritbattle_ssbwiki.jpg">
</picture>

### FighterBattle Metadata
File: calc_metadata_fighter_battle.txt<br/>
Source Page: https://www.ssbwiki.com/Adventure_Mode:_World_of_Light#Fighter_Battles<br/>
Parsing Methods: SaveDataManager::CompileBattleFighterData

This metadata contains the battle information for every fighter battle, such as power level and affinity. While the default calculator does not obtain it, the metadata also contains the stage.

To update this file, go to the source page. Click the 'Edit' button next to the 'Fighter Battles' header. Begin copying from the first '|-' after the header stylings (the !Location line). Continue copying until you reach the '|}' line at the very end. Paste this into the metadata file and save.

<picture>
 <img alt="The 'Editing Adventure Mode: World of Light (section)' page on Smash Wiki for the Fighter Battles. Highlighting beings just after the '!Location' line." src="images/wiki_metadata_fighterbattle_ssbwiki.jpg">
</picture>

## Spirit Addendums

<picture>
 <img alt="A screenshot snippet of the 'spirit_addendum_default_missingseries.json' file, which is a spirit addendum file. It shows adding the missing series to certain spirits in the game." src="images/wiki_spiritadd_missingseries.jpg" align="Right">
</picture>

The spirit metadata may not have everything you need. For example, three spirits in the game (Noah & Mio, The 13 Sentinel Pilots, and Zagreus) are inexplicably missing series in the official game, and thus the metadata reflects this. You may also be doing a custom run and need to add other spirits. If you wish to fix this, you can use addendum .json files.

Addendums are to be placed in the '_data/_spiritadd/' directory. If this directory does not exist, one is created for you, along with an example file titled 'spirit_addendum_example.json'. The data in the '_data_default.zip' folder on the Releases page comes with two default files. One fixes the missing series on the three spirits mentioned above. The other adds series for all fighter battles, which is not able to be obtained from the Smash Wiki metadata.

These files are simple dictionaries of sanitized spirit names to their SpiritData. If you want to change a value, simply add it as a line (see the anatomy below) as a json file in the directory. If you want to ensure a value is not changed, omit its line, or leave its value as 'null'. You can have an entry listed in multiple addendum files, but note that the files are loaded in alphabetical order.

This is the SpiritMetaDataCollection serializable class. Note that though it is named 'Spirit', you can add any name to this data, so long as it is unique.

* _metadata
  * Dictionary of String to Struct.
  * Key: String. The sanitized name of the entry.
  * Value: Struct - SpiritData. The metadata of the entry.
    * spiritName
      * String. The display name of the entry.
    * series
      * String. The name of the series the entry belongs to. If it belongs to a single game, only the game name is placed, matching the official game.
    * ability
      * String. The name of the entry 's ability, if it has one. If it does not have one, you can enter 'None'.
    * BattleAffinity
      * Int (Enum - SpiritAffinity). The affinity of the entry in its battle. Note that bosses have no battle affinity, but their related spirits are Neutral. However, metadata does not list these spirits as having spirit battles in the first place.
      * 0 - None
      * 1 - Neutral
      * 2 - Attack
      * 3 - Shield
      * 4 - Grab
    * Type
      * Int (Enum - SpiritType). The type of the entry when being used.
      * 0 - None
      * 1 - Fighter
      * 2 - Primary
      * 3 - Support
      * 4 - Master
    * ClassRank
      * Int. The star ranking of the spirit.
    * SlotCount
      * Int. The number of slots the spirit has (Primary) or takes up (Support).
    * BattlePower
      * Int. The battle power of the entry's battle. Note that bosses have no power listed in game.
    * IsSpiritBoard
      * Bool. If true, the spirit can be battled on the Spirit Board.
    * IsWOL
      * Bool. If true, the entry can be found in World of Light.
    * IsWOLReward
      * Bool. If true, the entry is in World of Light, but only as some sort of reward like a treasure chest, rather than a battle.

<br clear="Right"/>