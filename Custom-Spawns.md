
## Custom Spawns

* All spawn files belong in `reframework/quests/spawn/stage`.
* Spawn files are `.json` files just like the quest files.
* Each spawn file corresponds to one map.
* Spawns a monster-independent. That means one spawn can be used for all monsters.

## Adding a custom spawn for a specific map

1. Copy the example file into your `stage` directory.
2. Open the file with any text editor, I recommend VSCode.
3. Change the `Map` property to whichever map you want. (List of maps below)

* A "Setter" is a singular spawn possibility on a map. There can be an any number of setters in each file.
* Each "Setter" has a "SetName", which is the text that corresponds to the "Set Name" in the quest editor. Make this something unique.
* Each Setter has **exactly 3** spawns.
* To change a spawn to an already existing one, you can simply change the Area to the Area ID, and the Subspawn to 0, 1, or 2.
  
4. To add a completely new spawn, take a look at the `Coordinates` property inside the spawn.
This defines the exact location a monster spawns in. It consists of 3 floats, X, Y, and Z. Change these values to wherever on the map you want your monster to spawn.

5. Now you can pick any *unique* combination of `Area` and `SubSpawn`, however I recommend you follow some sort of numbering scheme, like actually using the Area ID, and then numbering subspawns from 0-2.

6. Finally, repeat this process for the other 3 spawns if you wish to have multiple spawns. If **not**, you can simply set the `Chance` property of all other spawns in this Setter to 0.

**Note:** If you **don't** want to define custom coordinates, set the `Coordinates` property to `null`. However keep in mind that, unless a spawn already exists (in which case, why even do this?), you *have* to define your own coordinates.

7. If you want to lock your spawn file to a specific quest only, you can change the `QuestID` property to reflect your quest ID. Otherwise leave it at -1.
7. Save everything, and edit your quest to reflect the `SetName` you defined in the spawn file.

## Map IDs
```json
{
    "0": "Stage_Name_00",
    "1": "Shrine Ruins",
    "2": "Sandy Plains",
    "3": "Flooded Forest",
    "4": "Frost Caverns",
    "5": "Lava Caverns",
    "6": "Stage_Name_06",
    "7": "Red Stronghold",
    "8": "Stage_Name_08",
    "9": "Infernal Springs",
    "10": "Arena",
    "11": "Coral Palace",
    "12": "Jungle",
    "13": "Citadel",
    "14": "Forlorn Arena",
    "15": "Yawning Abyss",
    "16": "Stage_Name_42"
}
```
