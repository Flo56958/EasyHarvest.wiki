### Player
* _enable:_ [_boolean_] should the feature be enabled or not [default: true]
* _Damage_: [_integer_] what Damage should the tool get when harvesting (will be cast to short) [default: 1]
* _includeEnchantments_: [_boolean_] should the enchantment of the tool be recognized by the plugin [default: true]
* _playSound_: [_boolean_] should there be a harvesting sound or not [default: true]
* _replant_: [_boolean_] Should there be replanting after harvest [default: true]
* _AllowAnyTool_: [_boolean_] If true: you can harvest with anything (even bare hand) [default: false]
* _acceptedTools_: [list of _string_ / _material_]: change the item/tool that can harvest (must be written like WOOD_HOE)
a list of every Material (version-dependent!) can be found [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html). (Is irrelevant if AllowAnyTool is true)

### Harvester
* _enable_: [_boolean_] should the feature be enabled or not [default: false]
* _Range_: [_integer_] sets the radius of the harvesting area around the Harvester [default: 3]
* _playSound_: [_boolean_] should there be a harvesting sound or not [default: true]
* _replant_: [_boolean_] Should there be replanting after harvest [default: true]
* _AmountPerHarvest_: [_integer_] sets the amount per crop loot per harvest

### GrowthStopper:
* enable: false
* BlockType: sets the block type for the GrowthStopper (must be written like DIAMOND_BLOCK)
a list of every Material (version-dependent!) can be found [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) [default: SOUL_SAND]