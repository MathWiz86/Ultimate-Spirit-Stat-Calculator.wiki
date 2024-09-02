# Creating and Loading Save Data

When you first open the calculator, you likely do not have any save data. Save data is stored in the '_data/_saves/' directory. If you have no saves in here, you'll be brought to the 'Create Save Data' page.

## Creating Save Data

<picture>
 <img alt="The main page of the Create Save Data menu. This has the default settings found in '_data/calc_data_settings.json'." src="images/wiki_createsave_main.jpg" width="1280">
</picture>

On this screen, you are able to create a fresh save file for stat tracking. You will not be allowed to click the 'Create Save' button until you have given the data a unique name in the top bar.

### Players
On the right side, under 'PLAYERS', you can input the names of each player, with one player's name per line. The list allows adding up to 10 player names. In the save data, players are indexed based on the order, so it is not recommended to edit this order later!

### Bosses
Underneath, there is a 'BOSSES' input. You can input the names of each boss fight you wish to add to the data ahead of time. Add each boss's name on a separate line. This data is not added in the 'Spirit Board' preset.

### Presets
You can select a preset to preload battles into the save data, so that you do not have to create them later.

* Blank Preset
  * This preset only adds the boss battles listed in the 'BOSSES' input section. You must add all other battles manually.
* World of Light Preset
  * This preset adds all spirit battles that are found in World of Light, all Fighter Battles, and all bosses listed in the 'BOSSES' input section.
* Spirit Board Preset
  * This preset adds all spirit battles that can be fought on the Spirit Board. This does not add spirits only found in World of Light (such as Master Spirits), fighter battles, or boss battles.

Once you have changed your settings and added a file name, you can click 'Create Save' to be brought to the Save Select menu.

## Loading Save Data
<picture>
 <img alt="The main page of the Load Save menu. This shows a list of all your save data, and presently shows a test save data titled 'Main' There is also a button titled 'Create New Save' to reload the Create Save Menu." src="images/wiki_loadsave_main.jpg" width="1280">
</picture>

Once you have save data, you are brought to the Save Select menu. Here, all .json files found in the '_data/_saves/' directory. Here, simply click on the file you wish to load. You can also create new save data from this screen by clicking the 'Create New Save' button.