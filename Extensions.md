# For Modpack Developers

Professions includes support for [FTB Quests](https://www.curseforge.com/minecraft/mc-mods/ftb-quests-fabric) Includes two quest trigger types. The first is if the player has joined a profession, and the second checks the players level for an occupation.

# For Mod Developers

A number of things can be changed in the mod. If you want to add a different storage method that isn't json, you can listen for a `STORAGE_CALLBACK` event and set your storage in there. the `STORAGE_FINALIZATION_EVENT` will be the final storage method

If you for some reason need to add your own serializer into the profession serializer GSON, there is a `SERIALIZER_CALLBACK` event you can listen for as well.

Professions can be expanded well beyond what is currently in the mod, if you want custom [Actions](https://github.com/ExcessiveAmountsOfZombies/Professions/blob/master/src/main/java/com/epherical/professions/profession/action/Action.java), [Conditions](https://github.com/ExcessiveAmountsOfZombies/Professions/blob/master/src/main/java/com/epherical/professions/profession/conditions/ActionCondition.java), or [Rewards](https://github.com/ExcessiveAmountsOfZombies/Professions/blob/master/src/main/java/com/epherical/professions/profession/rewards/Reward.java), all of these can be added with relative ease.
