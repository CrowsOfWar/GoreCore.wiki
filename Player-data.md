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

##Player data
First, we will create player data.

Create a class extending `com.crowsofwar.data.PlayerData`. This class will encapsulate all the data you need to store.

There is an instance of this class for each player. So, you are safe to store the necessary data in fields. I recommend you create getters and setters instead of simply using public fields.

**IMPORTANT:** You must call `super.saveChanges()` every time you need player data to be saved.

[Example player data](https://github.com/CrowsOfWar/AvatarMod/blob/master/src/main/java/com/crowsofwar/avatar/common/data/AvatarPlayerData.java)

## World data
Now, we can create the world data.

Create a new class extending `com.crowsofwar.data.WorldDataPlayers<? extends PlayerData>`. The generic parameter should be the type of your player data class.

Example class declaration:  
`public class AvatarWorldData extends WorldDataPlayers<AvatarPlayerData>`

You will need to create a few constructors:
- Constructor with no arguments (required by reflection)
- Constructor with KEY argument (ignore the argument)

For both constructors, call `super(String)`. The parameter should be your World Data Key.

Let me explain- the world data key is the filename of your world data. I store it in a constant and use that to simplify things.

So example constructors are:  
`public static final String KEY = "MyWorldData"; // Will be stored in ".minecraft/saves/WORLD/data/MyWorldData.dat"
public MyWorldData() {
  super(KEY);
}
public MyWorldData(String passedKey) {
  super(KEY); // Ignore passed parameter
}`

You should also implement any abstract methods. They are self-explanatory.

For convenient world data access, I recommend you create a static method in your world data class:  
`public static MyWorldData getDataFromWorld(World world) {
	return WorldDataPlayers.getDataForWorld(MyWorldData.class, WORLD_DATA_KEY, world, false);
}`

The last argument is whether you want your world data to be separate for each dimension. So there would be a different world data for the Overworld, the Nether, the End, etc. (This feature is untested, send any issues to me)

[Example world data class](https://github.com/CrowsOfWar/AvatarMod/blob/master/src/main/java/com/crowsofwar/avatar/common/data/AvatarWorldData.java)

##Fetching the data
WIP

##Syncing between server/client
WIP
