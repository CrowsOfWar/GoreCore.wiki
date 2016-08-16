> THIS IS DESIGNED FOR UPCOMING VERSIONS OF GORECORE

> INFORMATION PRESENTED HERE MAY NOT REFLECT CURRENT VERSION OF GORECORE

# Installing GoreCore for development

Welcome to GoreCore! I assume that you are here because you want to use GoreCore's features to streamline your mod's development. In order to get started, you will need to set up GoreCore to use in your mod.

## Download necessary files

First, you will need to download the necessary files for GoreCore. This is very simple.

Go to the [GoreCore releases page](https://github.com/CrowsOfWar/GoreCore/releases). This is a list of all versions of GoreCore. Look at the first (latest) release. Here is what you need to download:

Deobfuscated/development edition (jar)  
Source code (zip)

You can place these in a convenient location, such as the folder of your mod. After you have acquired both the source code and the .jar file, proceed to the next step.

## Add GoreCore to your IDE

**This tutorial assumes you are using Eclipse.** If you are using a different IDE, such as IntelliJ or NetBeans, you will have to consult your IDE's manual on adding JAR libraries.

Open Eclipse. Right click on the Minecraft project and select `Build Path -> Configure Build Path`. Click on the `Libraries` tab, then press `Add External JARs` button.

This will open a pop-up that asks you for the location of the GoreCore JAR file. Please select it (make sure it's the deobfuscated jar!).

On the long list of JAR libraries, the "GoreCore" library will appear somewhere in there. Locate it, then press the little dropdown arrow to the left of the library name.

Double click `Source Attachment`. Select `External Location`, then `External File`. Select the Source ZIP that you downloaded.

Good, you are completed with installation of the library. To ensure that you followed the right steps, to any class, try importing "com.crowsofwar.gorecore.GoreCore". If it compiles without an error, good job! You installed the GoreCore library.

## Code changes

To prevent crashes when building your mod, please follow these steps.

### Add "dependencies" element to your @Mod annotation

To ensure that GoreCore is loaded before your mod, add this text to your @Mod annotation:  
`, dependencies = "required-after:GoreCore"`

Example BEFORE:  
`@Mod(modid="MyMod", name="My Mod", version="1.0")`  
Example AFTER:  
`@Mod(modid="MyMod", name="My Mod", version="1.0", dependencies = "required-after:GoreCore")`

### build.gradle
Add the following code to your dependencies task:  
`compile files("C:/path/to/gore-core-deobfuscated.jar")`  
(Make sure that you type in the *deobfuscated* jar file!)

Also, add the following code in the global context:  
```groovy
sourceCompatibility = JavaVersion.VERSION_1_8
targetCompatibility = JavaVersion.VERSION_1_8
```
This ensures that it is compiled with Java 8. You'll need this because - guess what - GoreCore uses Java 8.

Don't worry, since Minecraft automatically installs a JRE for the player, you don't need to worry about your users not having Java 8. (If YOU don't have Java 8, I advise that you get with the game. Java 8 was released 2 years ago.)

## Finished!

Why not read some other pages on the wiki to make use of the uber useful utilities unlocked by using GoreCore?
