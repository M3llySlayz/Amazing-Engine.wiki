Ever wanted to make an option for your mod but don't want to compile a whole engine for literally *one thing?* Amazing Engine has that covered.

# Okay, so how do I make one?

In your mod's root folder (y'know, the one with pack.json), make a folder called `options`.

![image](https://github.com/M3llySlayz/Amazing-Engine/assets/78555659/1f6d18e8-eb17-4e0a-bf6e-9906f4f25760)

The next folder you make will actually depend on where you want this option to go. You have more choices than usual due to Amazing Engine's extra options, so here's a list.
* GameplaySettingsSubState
* GraphicsSettingsSubState
* VisualsSubState
* UISubState
* MusicSettingsSubState
* NoteSettingsSubState
* OtherSettingsSubState
* DevSettingsSubState (Note that putting options in here will require Dev Mode to access them.)

From there, you may have to do some research to get what you're looking for from your option, but here's two simple pieces of code for you to put in a JSON with the name of your choosing.

*If you just want a checkbox:*
```json
{
    "name": "Game Mechanics",
    "variable": "mechanic"
}
```

*If you want an option with multiple things to choose from:*
```json
{
    "name": "Mechanics Difficulties: ",
    "description": "How difficult should the mechanics be.",
    "variable": "mechDiff",
    "type": "string",
    "options": ["Easy", "Normal", "Hard"],
    "defaultValue": "Normal"
}
```

# Cool, but how do I actually use these now?

In any LUA script, to grab the option data you're looking for, just do `getOptionSave('your option variable name here in quotes', true)`.

The `true` in that statement means that the option you're grabbing is a *modded* option. **This means you can also use this function for *default* options if you need.**
You can also grab the options of other mods, by doing `getOptionSave('the option name in quotes', true, "the mod folder of the option you're grabbing in quotes")`
The same holds true for setting data (`setOptionSave()`), but remember to run `saveSettings()` after setting it if you want it to stay that way.

As for loading every option so as not to get outdated values, you can do `loadJsonOptions()`. If you want to include the global mods folder in loading, do `loadJsonOptions(true)`, and if you want other mod folders, you can mix it up with `loadJsonOptions(true, {'one mod folder in quotes', 'yet another folder in quotes', 'you get the idea'})`.

You can make as many options as you want, by the way.