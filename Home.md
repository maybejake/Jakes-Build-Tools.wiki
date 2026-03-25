Jake's Build Tools is a datapack that adds several useful quality-of-life tools and items that help the player in many ways! These items were specifically designed to fit the vibe of vanilla minecraft, and to not break normal progression or the vanilla gameplay loop too much. 

Mod downloads are available on Modrinth, but this is first and foremost a datapack. This means that there may be some quirks that set it aside from other mods made specifically for their respective mod loaders. This also means that the items added will not appear in the creative inventory, or in mods like JEI or REI. 

|Items|   |
|---|---|
| [Owner's Manual](https://github.com/maybejake/Jakes-Build-Tools/wiki/Owners-Manual) | <img width="32" height="32" alt="owners_manual" src="https://github.com/user-attachments/assets/0d6f803c-1c5b-4586-a627-a9610c8f1bd2" /> |
| [Mining Helmet](https://github.com/maybejake/Jakes-Build-Tools/wiki/Mining-Helmet) | <img width="32" height="32" alt="mining_helmet_item" src="https://github.com/user-attachments/assets/0d6efa75-e6a1-45c9-9733-9d50f4e20b79" /> |
| [Block Wrench](https://github.com/maybejake/Jakes-Build-Tools/wiki/Block-Wrench) | ![wrench big](https://github.com/user-attachments/assets/7e49a5ec-5373-422d-b210-17787c0cb31e) |
| [Void Bucket](https://github.com/maybejake/Jakes-Build-Tools/wiki/Void-Bucket) | ![void_bucket](https://github.com/user-attachments/assets/64d921a4-e960-44ef-9478-1ea9876d5f2a) |
| [Hammer](https://github.com/maybejake/Jakes-Build-Tools/wiki/Hammer) | ![hammer](https://github.com/user-attachments/assets/121fe4be-2527-4516-900d-401e2f95ec21) |
| [Hardhat](https://github.com/maybejake/Jakes-Build-Tools/wiki/Hardhat) | ![hardhat](https://github.com/user-attachments/assets/20b17ce8-400a-4da7-a24f-c3369035b331) |
| [Mob Bag](https://github.com/maybejake/Jakes-Build-Tools/wiki/Mob-Bag) | ![mob_bag_empty](https://github.com/user-attachments/assets/6016d87b-d8ee-4754-8a3f-853bea564d79) |
| [Grass Starter](https://github.com/maybejake/Jakes-Build-Tools/wiki/Grass-Starter) | ![grass_starter](https://github.com/user-attachments/assets/7407580a-99c8-4029-9255-49bbc36feca4) |
| [Experience Flask](https://github.com/maybejake/Jakes-Build-Tools/wiki/Experience-Flask) | ![experience_flask_3](https://github.com/user-attachments/assets/f37cc9aa-c716-49d7-aefb-71b41b68fda8) |
| [Item Magnet](https://github.com/maybejake/Jakes-Build-Tools/wiki/Item-Magnet) | ![item_magnet](https://github.com/user-attachments/assets/7f23c2af-9cba-42b1-b60b-120096d53e3a) |
| [Void Bundle](https://github.com/maybejake/Jakes-Build-Tools/wiki/Void-Bundle) | ![void_bundle](https://github.com/user-attachments/assets/ca817b55-e199-4352-b7d5-ca378a48f183) |
| [Trowels](https://github.com/maybejake/Jakes-Build-Tools/wiki/Trowels) | ![iron_trowel](https://github.com/user-attachments/assets/59c476e7-c230-4343-96e2-e58ad97d9bf1) |
| [Chisels](https://github.com/maybejake/Jakes-Build-Tools/wiki/Chisels) | ![iron_chisel](https://github.com/user-attachments/assets/a11b8f6b-87b4-41f8-b381-e76d0cb1eb7a) |
| [Rope Ladder](https://github.com/maybejake/Jakes-Build-Tools/wiki/Rope-Ladder) | ![rope_ladder](https://github.com/user-attachments/assets/44009e75-c494-45a7-90ca-23754e5abf10) |
| [Tape Measure](https://github.com/maybejake/Jakes-Build-Tools/wiki/Tape-Measure) | ![tape_measure_in](https://github.com/user-attachments/assets/eea9e624-302e-4e98-aeaa-94f464b1d661) |

# Commands
Jake's Build Tools has a command for each item, that gives the item to you! They can be seen [here](https://github.com/maybejake/Jakes-Build-Tools/wiki/Commands)!

# Pack Customisation
Not a fan of one of the items in the pack? As of version 4.0, the pack is now modular! Inside the pack zip, inside the data folder, you will find a bunch of folders named after each of the items in the pack. Just simply delete the folder of the item you want to remove! This will remove its code, recipe and advancements. From version 5.0 onwards, this will also remove the page of that tool from the Owner's Manual.

If you're using the mod version, you will need to open up the jar file using some software such as winrar or 7zip, then follow the same steps as above.

# Dynamic Command Feedback
By nature of how Mojang made dialogs work, turning pages in the owner's manual will put a trigger message in the chat. This can be annoying for some players, here's 2 methods of disabling it:
- Run `/gamerule send_command_feedback false`. This will disable command feedback altogether, which will affect the output of other commands.
- Run `/function dcf:on`. This will only disable the `send_command_feedback` gamerule when someone has an owner's manual open.

The dynamic command feedback setting also applies to other datapacks of mine that use dialog books, such as [Crop & Kettle](https://github.com/maybejake/crop-and-kettle).