# Player data

> This article only works for upcoming versions of GoreCore. It is also incomplete.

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

**Compiler errors**

Upon extending the GoreCore class, you will recieve errors. You will need to implement a constructor and 2 abstract methods. 

Constructor: Just pass the arguments along to super().  
```java
public MyPlayerData(GoreCoreDataSaver dataSaver, UUID playerID) {
    super(dataSaver, playerID);
}
```  

Abstract methods: These are very important. They are: `readPlayerDataFromNBT` and `writePlayerDataToNBT`.  
In each method, you recieve a NBTTagCompound. You can then use the NBT to save and load different values to and from player data.

**Actually storing data**

There is an instance of this class for each player. So, you are safe to store the necessary data in fields:  
```java
private int gold;
```

You seriously should use getters and setters instead of public fields. It's just bad practice not to. And...

IMPORTANT: To make sure your data gets saved, you NEED to call `super.saveChanges()`. Otherwise, the data will not be marked for saving and the data **MIGHT NOT BE SAVED**.

So here is what the setter would look like:  
```java
public void setGold(int gold) {
    this.gold = gold;
    super.saveChanges(); // Mark the data so that it will get saved
}
```

**NBT Crash Course** (skip if you already can use NBT)

Right now, we have gold set up, but it's not saved to the actual file.

To do so, you need to put code in methods `readPlayerDataFromNBT` and `writePlayerDataToNBT`. They are overriden from the superclass.

You are passed a parameter which is an NBTTagCompound. It has many methods which you use to read/store data.

The NBT compound works very much like a map. You can store data and retrieve it using a key. The key is a string, which specifies the name of the data. Here is an example of storing a couple values into a NBT:

```
KEY (String)   VALUE       TYPE OF VALUE
Size           3.4         Double
Name           "Joe"       String
Coins          9           Integer
```

As you can see, the difference between the NBT and the map is that you can store many different data types in NBT (Strings, integers, floats...), but you can only store 1 data type in a map (specified using generics).

You would use these methods for retrieving the values:
```java
double size = nbt.getDouble("Size"); // Method 'getDouble(String key)': Gets the mapping from that key as a double.
String name = nbt.getString("Name"); // Method 'getString(String key)': Gets the mapping from that key as a String.
int coins = nbt.getInteger("Coins"); // Method 'getInteger(String key)': Gets the mapping from that key as an int.
```

And then these to set the values:
```java
nbt.setDouble("Size", 3.4); // Set Size to 3.4
nbt.setString("Name", "Joe"); // Set Name to "Joe"
nbt.setInteger("Coins", 9); // Set Coins to 9
```

P.S. I recommend that you [download NBTExplorer](http://www.minecraftforum.net/forums/mapping-and-modding/minecraft-tools/1262665-nbtexplorer-nbt-editor-for-windows-and-mac) to be able to edit NBT files (.dat).

**Using the NBT**

Now that we know how to use the NBT to save/load values based on their respective keys, we can utilize this to add saving/loading.

For `readPlayerDataFromNBT`:
```java
@Override
public void readPlayerDataFromNBT(NBTTagCompound nbt) {
    this.gold = nbt.getInteger("Gold");
}
```

For `writePlayerDataToNBT`:  
```java
@Override
public void writePlayerDataToNBT(NBTTagCompound nbt) {
    nbt.setInteger("Gold", this.gold);
}
```

Simple!

[Example player data](https://github.com/CrowsOfWar/AvatarMod/blob/master/src/main/java/com/crowsofwar/avatar/common/data/AvatarPlayerData.java)

## World data
Now, we can create the world data.

Create a new class extending `com.crowsofwar.data.WorldDataPlayers<? extends PlayerData>`. The generic parameter should be the type of your player data class.

Example class declaration:  
`public class AvatarWorldData extends WorldDataPlayers<AvatarPlayerData>`

**Implementing the class**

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

**Fetching world data**

For convenient world data access, I recommend you create a static method in your world data class:  
`public static MyWorldData getDataFromWorld(World world) {  
	return WorldDataPlayers.getDataForWorld(MyWorldData.class, WORLD_DATA_KEY, world, false);  
}`

You can then call `MyWorldData.getDataFromWorld(world)` to get access to your world data if you need it.

[Example world data class](https://github.com/CrowsOfWar/AvatarMod/blob/master/src/main/java/com/crowsofwar/avatar/common/data/AvatarWorldData.java)

##Fetching the data
WIP

##Syncing between server/client
WIP
