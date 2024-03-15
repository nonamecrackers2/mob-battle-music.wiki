Mob Battle Music tries to be as expandable and customizable as possible, allowing players, modpack developers, etc. to add, customize, and replace music tracks in the mod.

Everything below is powered by [resource packs](https://minecraft.wiki/w/Resource_pack). Please be familiar with their formatting before getting started.

## **Prerequisites:**
- Knowledge on JSON syntax/formatting
- How to construct your own resource pack

# Replacing existing tracks

_Functional as of all versions of the mod_

If you'd like to replace the music added by the mod, follow the steps below:

1. In your resource pack, create the directory ``assets/mobbattlemusic/sounds``.
2. Place your sound file in this newly created directory.

> Note: All your sounds must be .ogg files.

3. Rename your sound file to the name of the track you'd like to replace. For example, if you'd like to replace the aggressive music track, rename your sound file ``aggro_track.ogg``.
	- Aggressive (attacking) music track: ``aggro_track.ogg``
	- Ambient (non-aggressive) music track: ``non_aggro_track.ogg``
	- Player track: ``player_track.ogg``
4. Repeat for as many sounds you'd like to replace.
5. Load your resource pack, or reload resources if it's already loaded using F3 + T.
6. Tada!

# Randomizing music

_Functional as of all versions of the mod_

If you'd like to add extra songs that play randomly when a certain track plays, you can modify the mod's ``sounds.json`` file to define extra sound files for each track type.

Before starting, make sure all your sound files that you wish to add is in the directory ``assets/namespace/sounds``. Replace ``namespace`` with the name of your resource pack, with no spaces, special characters, or capitalization (e.x. ``super_epic_resource_pack``).

> Note: All your sounds must be .ogg files. **Make sure their file name is appropriate; it should have no spaces, special characters, or capitalization (e.x. ``super_epic_sound.ogg``).**

Now, you can add them to the existing tracks:

1. Download the mod's ``sounds.json`` file: https://github.com/nonamecrackers2/mob-battle-music/blob/1.20.1/src/main/resources/assets/mobbattlemusic/sounds.json
2. Create a new directory in your resource pack: ``assets/mobbattlemusic``
3. Drag and drop the downloaded ``sounds.json`` file in to the newly created directory.
4. Open the ``sounds.json`` file. This is where we will add new sound files for specific track types.
5. Under the sound track you would like to modify (e.x. ``non_aggro_track``, ``aggro_track``, etc), create a new JSON object in the ``sounds`` JSON array, like below:

		"sounds": [
			//This is the pre-existing sound used by the mod. You can include it, change the sound file, or remove it entirely.
			{
				"name": "mobbattlemusic:non_aggro_track",
				"stream": true,
				"volume": 0.6
			},
			//This is the additional sound file you will be adding. You can duplicate this block and define as many sound files as you'd like.
			{
				//This is the name of your sound file, located in "assets/namespace/sounds/path.ogg"
				"name": "namespace:path",
				//Set stream to true, recommended for long sound files
				"stream": true,
				//The base volume, adjust if it's too loud/quiet in game
				"volume": 0.6
			}
		]
		//Make sure to remove all of these comments

6. Lastly, try it out by loading the resource pack in the game/reloading resources (with F3 + T if the resource pack is already loaded in)

> Note: Due to the game picking random tracks, you may get the same sound multiple times in a row. Also, the game will only pick a new random sound  once the track completely stops playing, and restarts from the beginning.

More info on the ``sounds.json`` syntax on the official Minecraft wiki: https://minecraft.wiki/w/Sounds.json

# Custom music tracks

_Functional as of **1.20.1-1.1.1**, **1.19.4-1.0.1**, and **1.19.2-1.0.1**_

You can add your own music tracks to the mod using JSON files.

1. To begin, create the directory ``assets/namespace/sounds`` in your resource pack. Replace ``namespace`` with the name of your resource pack, with no spaces, special characters, or capitalization (e.x. ``super_epic_resource_pack``).
2. Put all your sound files you would like to use in this directory.

> Note: All your sounds must be .ogg files. **Make sure their file name is appropriate; it should have no spaces, special characters, or capitalization (e.x. ``super_epic_sound.ogg``).**

3. Next, create a JSON file called ``sounds.json`` in ``assets/namespace``
4. Create a root JSON object using an open and closing curly brace ``{`` ``}``
5. Inside this root JSON object, create another with the name of your sound file, like below:
		
		//The root JSON object
		{
			//Name of your sound file
			"path":
			{
				"category": "records",
				"sounds": [{
					//The id of your sound, located in "assets/namespace/sounds/path.ogg"
					"name": "namespace:path",
					//Set stream to true, recommended for long sound files
					"stream": true,
					//The base volume, adjust if it's too loud/quiet in game
					"volume": 0.6
				}]
			}
		}
		//Make sure to remove all of these comments

6. Next, create the directory ``assets/namespace/music_tracks``. Again, replace ``namespace`` with the name of your resource pack you picked in step 1.
7. Create a new JSON file, titled the desired name of your music track.

> Note: The name does not overly matter, as it's not used by the mod in any way.

5. Create a root JSON object using an open and closing curly brace ``{`` ``}``
6. Populate this JSON object with the default required parameters, shown below.
7. Load the resource pack, or reload resources if it's already loaded (F3 + T)
8. Tada!

## Music Track Formatting/Parameters

These are the default parameters required in a music track JSON file, regardless of the ``type`` you choose:

- **``type``**: The track type you will be using, either ``mob_specific``, ``mob_list``, ``mob_tag``,  ``player_specific``, or ``player_specific_uuid``
- **``sound``** The id of your sound, in ``namespace:path`` format, with the file located in ``assets/namespace/sounds/path.ogg``
- **``priority``**: The priority your track. Determines if it should play above existing tracks. 0 is the highest priority and will play above the player track, while 1 will play over the aggressive music track, and 2 will play above the ambient track. Anything higher will have the lowest priority and play below all the built-in track types
- **``fade_time``**: The time, in ticks, it takes for the track to fade in and out

## Track types

### ``mob_specific``:

Used to play the track for a specific type of mob.

- **``mob``**: The ID of a mob. For example, ``minecraft:skeleton``

### ``mob_list``:

Used to play the track for various different kinds of mobs.

- **``mobs``**: A JSON array of mob ids. For example,

		"mobs": [
			"minecraft:skeleton",
			"minecraft:blaze"
		]

### ``mob_tag``:

Used to play the track for a group of mobs defined by a pre-existing tag.  Supports modded entity type tags.

- **``tag``**: The ID of an entity tag. For example, ``minecraft:raiders``

### ``player_specific``:

Used to play the track for a player with a specific name.

- **``player_name``**: The name of the player, e.x. ``nonamecrackers2``

### ``player_specific_uuid``:

Used to play the track for a player with a specific UUID.

- **``player_uuid``**: The UUID of a player

**If you're using ``mob_specific``, ``mob_list``, or ``mob_tag``**:

- **``group``**: Determines the group of mobs that the track will test against to see if it can play. One of either ``enemies`` or ``attacking``. Enemies is all nearby enemies, while attacking is only the mobs that are near the player and, well, attacking something.
- **``selector``**: Further narrow downs the mob group defined above by this selector. One of either ``any``, ``line_of_sight``, or ``on_screen``. 
	- ``any``: Any mob in the group
	- ``line_of_sight``: Only mobs that the player has line of sight to. They cannot be behind blocks or obstructed
	- ``on_screen``: Mob must be visible on the player's screen and has line of sight to the player

## Example use cases

- If you'd like to add boss music to a specific boss, use ``mob_specific`` with ``group`` set to ``enemies``, ``selector`` set to ``any`` and ``priority`` set to ``0``.

> Note: You may need to increase the maxMobSearchRadius config option if the boss is large and the music isn't playing.

- If you'd like to add custom background music for certain mobs such as skeletons and strays, you can use ``mob_list`` with ``group`` set to ``enemies``, ``selector`` set to ``line_of_sight``, and ``priority`` set to ``2``.
- If you'd like to add battle music for a group of mods such as all the raiders during a raid, use ``mob_tag`` with ``tag`` set to ``minecraft:raiders``, ``group`` set to ``attacking``, ``selector`` set to ``on_screen``, and ``priority`` set to ``1``

## Pre-built examples

These examples are made using 1.20.1. They should work with other versions of the mod as well. **Make sure to update the pack.mcmeta's format version if you're using other MC versions!**

- [Music replacement example](https://www.mediafire.com/file/zb9iimspjg4bcfw/Music_Replacement_Example.zip/file)
- [Random music variation example](https://www.mediafire.com/file/ibndkvah4hd8e25/Random_Music_Variation_Example.zip/file)
- [Custom music tracks example](https://www.mediafire.com/file/zcfcaxtz9wl0flm/Custom_Music_Tracks_Example.zip/file)

If you'd like to see more features expanded on to this system, let us know by creating an issue in the [issues section](https://github.com/nonamecrackers2/mob-battle-music/issues). Let us know if there is any error with this documentation as well.