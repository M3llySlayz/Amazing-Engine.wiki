In Amazing Engine, custom achievements are now fully possible using JSON and LUA files.

# Okay, so how do I make one?

In your mod's root folder (y'know, the one with pack.json), make a folder called `achievements`.

![Image of the folder directory](https://github.com/M3llySlayz/Amazing-Engine/assets/78555659/a5df086e-04b1-4790-8f41-9c534f1ff4fd)

Once there, prepare yourself.

## JSON

Make a JSON called whatever you want, and use this code as reference:

```json
{
	"name": "Road to Ten Million",
	"desc": "Gain 10 Million scores in total.",
	"save_tag": "ten_million",
	"hidden": false,
	"clearAchievements": true,
        "week_nomiss": null,
        "lua_code": null,
	"global": null,
	"index": -1,
        "song": ""
}
```

### Whoa, that's a lot of properties. What means what?

* Name - Self explanatory.
* Desc - Description, self explanatory.
* Save Tag - What your achievement will be referred to as when it comes to code.
* Hidden - whether or not the achievement will be visible in the Achievements Menu when it's not unlocked.
* Clear Achievements - Wipes the whole board. Should only be used ONCE per modpack.
* Week No Miss - Determines a week you need to FC to unlock this achievement. Should ALWAYS end in _nomiss (Example: weekA_nomiss)
* Lua Code - The LUA Script referred to as the achievement unlocker.
* Index - its position, if -1 it will appear at the BOTTOM of the Achievements Menu, 0 puts it at the TOP.
* Song - The song this achievement is intended for; if you're not playing this song, the achievement is **impossible** to get.

* Global - Absolutely bonkers. If you want all your achievements in just ONE file, use this format:

```json
{
	"name": "",
	"desc": "",
	"save_tag": "",
	"hidden": false,
	"clearAchievements": false,
	"index": null,
        "song": null,
        "global":  [
            ["Road to Ten Million", "Gain 10 Million scores in total.", "ten_million", false],
            ["Road to a Billion", "Gain 1 Billion scores in total.", "one_billion", false]
        ]
}
```
Note that this has the effect that clearAchievements has, and will wipe ALL other achievements from the menu. **First element is name, second is description,
third is the save tag and icon file name, and fourth is the invisibility until unlocked.**

## LUA

Lua is nothing special, though there are some differences.
Just use `giveAchievement('put the save tag here in quotes')` to unlock the achievement.
If the achievement is already unlocked or the achievement doesn't exist or the LUA script isn't defined in `lua_code`, giveAchievement is ignored.


## Images

Put your achievement image in `images/achievements` with the same name as the save tag for your achievement.