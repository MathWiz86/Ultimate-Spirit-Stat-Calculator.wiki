**THIS IS FOR ADVANCED USERS ONLY, AND ONLY IF YOU ARE MAKING YOUR OWN CUSTOM VERSIONS OF THE CALCULATOR**

If you are making a new version of the calculator save data, you should generally resolve any disputes in the json file with `ICalculatorData::Validate`, inherited by all save data types, in order to ensure data is still valid. However, if you changed a variable's name or type, which cannot be resolved, you would normally have to delete that save and start fresh.

However, you can attempt to revive the data by using LegacyData. This can be found in LegacyData.cs.

## Creating a Legacy Data Handler

First, ensure that you have incremented the `_saveVersion` in `CalculatorSaveData`. That way, the save is marked as different.

The main class to use is `CalculatorSaveData_Legacy_Base`. This is intended to be a replica of `CalculatorSaveData`, down to the variable name, so that a .json file can be parsed into it. The base only has one variable, which is shared in all save data files.

* _saveVersion
  * Int. The save version of the file.

Then, there are two functions to override.
* `IsValidLegacyData(string dataString)` - Called after the data is created, and passes in the .json string used to create the data. Use this as a last minute check if necessary to ensure that the data matches this legacy class. Otherwise, it will be rejected and a different class will be used.
* `ConvertToNewSaveData()` - Converts this legacy data to the most up to date `CalculatorSaveData` and returns it. This is where you will need to do the most work.

`CalculatorSaveData_Legacy_V0_0` is a perfect example of how to create a legacy data handler.

Once you have created your class, add it to the `_legacyDataEntries` list in the `LegacyDataManager`.

## Converting The Save

Create a '_legacy' directory in the main '_data' directory. Add your old save data to this directory, and launch the calculator.
If new data was able to be created, it will be logged, and the new files will be placed in your '_saves' directory.

**Old data is not removed from the legacy folder. Ensure that once you're satisfied, you remove the legacy data so that it does not recreate on subsequent launches.**