# Player data

**Note: This article only works for upcoming versions of GoreCore.**

GoreCore allows you to efficiently store player data. I've done my best to make this simple to use and implement.

Unlike IExtendedEntityProperties, or other modern practices, GC world data stores data in the world data. This means you can always retrieve player data as long as you have a World. Most other methods would not let you get the data when the player is offline.

Why is this useful you ask? There are many possible applications, and every mod may have its own requirements, but here are a few.
- A server owner needs to edit an offline player's data.
- Get a list of other players with certain data. E.g. Get a list of all Earthbenders.

##Prerequisites
This tutorial assumes you have a decent understanding of Java. However, as long as you know basic OOP and inheritance, you should be good.

You must also have some experience with the Forge API to understand the relevant Minecraft classes.

## Getting started

We will need to extend a few classes to begin:
- `com.crowsofwar.data.PlayerData`
 - Holds the player data
 - Since this class is abstract, you will have to override a few necessary methods. Notably, saving and loading to NBT.
 - There is one instance of player data per player entity. Therefore, you can use fields to store the data.
- `com.crowsofwar.data.WorldDataPlayers<? extends PlayerData>`
 - The world data which holds your player data.
 - This class actually is an implementation of `WorldData` with the ability to store player data.
 - This class is generic. The parameter should be your player data.
 - If you'd like, you can store more data in this class than world data by using fields.


