# Software
We recommend using [Blockbench](https://blockbench.net/) for modeling and painting models. [Here](https://www.youtube.com/watch?v=dFRRinZMNNM) is a good tutorial on how to get started with Blockbench. You can install Blockbench to your computer, or use the browser version - they are identical. Note that when you download Blockbench, Windows 10 might complain about it being an unrecognized and insecure app. As of this writing, it is not dangerous, Windows just doesn't recognize the program and it's default is to not trust it.

# Directory Structure
Minecraft has a very specific directory structure for resource packs and it makes it easier to link textures to models if your local machine has this directory structure when applying textures. You can put the `SwordCraftOnlineResourcePack` folder anywhere you want, so long as all the folders inside match this structure, your assets should copy into the pack easily. 

[Here](https://cdn.peacefulcraft.net/resources/SwordCraftOnlineResourcePackTemplate.zip) is a zip file with the directory structure layed out below. You can create it as seen below; or download the zip file, extract it, and use that.
```
SwordCraftOnlineResourcePack
    assets
        minecraft
            models
                item
                    custom
                        [ put_custom_model_files_here.json ]
            textures
                custom
                    [ put_custom_texture_files_here.png ]
```
Models go into the `models/item/custom` folder and textures into teh `textures/custom` folder.

# File names
Minecraft is very picky about the file names for anything inside the resource pack. File names may only contain lowercase letters, numbers, and underscores. When naming files, follow this general convention:
```
name_of_the_thing_all_lower_case_with_each_word_separated_by_an_underscore
```