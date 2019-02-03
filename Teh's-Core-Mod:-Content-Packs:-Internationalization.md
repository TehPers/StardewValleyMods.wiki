Content packs require an `i18n` folder in the root of the content pack in order to find names and descriptions for custom items and perform custom translations. The rules for the `i18n` folder are the same as the rules for a SMAPI mod's `i18n` folder. You can view the details on the folder structure [here](https://stardewvalleywiki.com/Modding:Modder_Guide/APIs/Translation#i18n_folder).

## Common translation keys

Translation Key | Available Tokens | Description
--- | --- | ---
item.**\<item key>** | _None_ | The name of an item. **\<item key>** corresponds to the item's key in the content file where it's defined (for example `"candy"`).
item.**\<item key>**.description | _None_ | The description of an item. **\<item key>** corresponds to the item's key in the content file where it's defined (for example `"candy"`).
recipe.**\<recipe name>** | _None_ | The name of a recipe. **\<recipe name>** corresponds to the recipe's name in the content file where it's defined (for example `"Transmute Candy -> Diamond"`).
item.**\<recipe name>**.description | _None_ | The description of a recipe. **\<recipe name>** corresponds to the recipe's name in the content file where it's defined (for example `"Transmute Candy -> Diamond"`).
