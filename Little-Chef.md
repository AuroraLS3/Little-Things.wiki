# ![Little Chef](http://puu.sh/AL9q0/9b3101b9f1.png)

### Links:

- [Plugin Page](https://www.spigotmc.org/resources/little-chef.58065/)
- [Default Config](https://github.com/Rsl1122/Little-Things/blob/master/littlechef/src/main/resources/config.yml)

## Config format

```
Recipes:
  Your_recipe_name:
    In:
      Item: APPLE
    Out:
      Item: PUMPKIN_PIE
      Name: 'Apple pie'
      Amount: 2 
      Saturation: -1
  Your_second_recipe:
     ...
```

Optional variables have a default value if they are not specified.

Variable | Required | Default value | Description
-- | -- | -- | --
In.Item | **Yes** |  | Name of the material to cook. [See names here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)
Out.Item | **Yes** |  | Name of the output material. [See names here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)
Out.Name | No | *Item name* | Name of the output item.
Out.Amount | No | 1 | How many items are output per one input item.
Out.Saturation | No | 0 | Amount of additional hunger points a food item will satisfy. (Hunger points are added with a listener that looks for item meta)

If a recipe has invalid Item names a warning is displayed on the console and the recipe is not loaded.

## Commands & Permissions

Command | Permission | Description
-- | -- | --
littlechef reload | littlechef.reload | Reloads the plugin config. Restart may be required for removal of old recipes