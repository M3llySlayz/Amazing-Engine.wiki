If you've opened up the engine since 0.4, you've probably noticed that the screen you *usually* see isn't there different!

Upon clicking on Freeplay in the engine, you'll be greeted with something like this.

![A screenshot of FreeplayCategoryState](https://github.com/M3llySlayz/Amazing-Engine/assets/78555659/efbbf10f-5b0f-43e5-bd5f-938751b9ecea)

This is part of the new system we've developed to help mods better organize themselves, using a tool called **Freeplay Categories.**

# What are Freeplay Categories?

Freeplay Categories are tabs organizing every song into a section you decide. (The idea was originally from Dave and bambi)
These songs don't have to be in the same week, or even in a week at all, and you can change the difficulty set for each one.
This makes it easier to make super big mods with way too many songs, or even to just distinguish between one mod and another. (Ever had a chaotic Freeplay like this?)

![Image of disgusting Freeplay](https://github.com/M3llySlayz/Amazing-Engine/assets/78555659/215d9373-64db-41e7-ad40-6a234d0d0096)

(Note that each of these songs is in an entirely separate mod from each other.)

# Frequently Asked Questions (FAQ)
##  How do I make a Freeplay Category?

In your root mod folder (the one where your pack.json is) make a new folder called `categories`.

![Image of Folder directory](https://github.com/M3llySlayz/Amazing-Engine/assets/78555659/f9b4f16e-9fff-4d25-82ae-c88202099983)

This will be where all of your categories go. (If that wasn't obvious)

The next step here is to make a category file, but at the moment, there is no editor, so you will have to **edit it manually**. Fortunately, I can start you off!

[Attached is a category file used for testing.](https://cdn.discordapp.com/attachments/1089198419031101463/1120881639355060334/custom.json) Adding songs is as simple as copying, pasting, and editing a line, and adding a category is as simple as copying, pasting, renaming, and editing the file in the same folder! **NOTE: Your file name must match the category name!!**


In the end, your folder and files should look something like this:
![Image of a Finished Example](https://github.com/M3llySlayz/Amazing-Engine/assets/78555659/520f3a4c-2a23-4671-b8e7-18663d6fbfcb)

As for images, your category picture should go in `images/categories`, with the same name as your category. **NOT THE DISPLAY NAME, THE CATEGORY NAME!**

##  How do I unlock a category?

So you've made it to the point where your category fully works and all, but now you have to actually open it. What do you do?

![Image of a category that is locked](https://github.com/M3llySlayz/Amazing-Engine/assets/78555659/774782f6-a851-41ff-b326-436ae5c57154)

Simple! You can unlock any category however you want simply by using `unlockCategory(name of it here)` in LUA.

Example:
```lua
function onEndSong()
    if isStoryMode then
       unlockCategory('Week2')
    end
end
```

## All the songs in my category aren't working, and I don't think it's my chart files.
The Freeplay category system is written to read files with the same name as the category name. However, you may have made a mistake. **In the case that category file name doesn't match the category name, do this.**

![Image of a category file name that doesn't match the category name](https://github.com/M3llySlayz/Amazing-Engine/assets/99929173/fd957f20-e170-4a23-9bc0-fed7d7a5024f)

Check the category file and see if the category file name is matched. If it isn't, change the file name of the category, or if the category name doesn't match the file name, you can just change the `category` value in it.

![Image of inside a category file](https://github.com/M3llySlayz/Amazing-Engine/assets/99929173/6e8818ba-632f-4261-b224-115ca7669be2)

Everything should be working now, check in with the [Discord](https://discord.gg/KjeeBQ3fh3) if it still isn't working.