# Not finished!

GoreCore features a unique way to format chat messages, which makes coloring a breeze. It also encourages you to organize all your chat messages more neatly.

The difference between GoreCore chat coloring and vanilla is that you actually do the coloring inside the language file. This way, colorings can be modified/rearranged if the order of the sentence changes (e.g. in Spanish, you say adjectives _after_ the noun).

## Quick demo

Vanilla method of colored chat:
```java
player.addChatMessage(new ChatComponentTranslation("You got " + TextFormatting.AQUA + xp + TextFormatting.RESET + " experience from defeating " + TextFormatting.AQUA + mob.getName() + EnumChatFormatting.RESET + "!"));
```
Pretty awkward for a little message, huh? How about this:  
```java
ChatMessages.MSG_GOT_EXP.send(player, xp, mob.getName());
```
And then your coloring is done inside the lang file:  
`mymod.gotExp=You got [aqua]${xp}[/aqua] experience from defeating [aqua]${mobName}[/aqua]!`
Much better!

## ChatMessage class

In order to get coloring, you need to use the new class `ChatMessage`. This, as you may expect, represents a chat message. You can create one like so:

`ChatMessage.newChatMessage(translationKey)`

This is how you are going to create them, at least until you learn more about customization.

To actually send the message, it is quite simple. Just use `myChatMessage.send(player)`.

For quick access, you can keep all your chat messages in a class using constants. Here's an example:
```java
// MyChatMessages.java

// I recommend that you use a static import
import static com.crowsofwar.gorecore.chat.ChatMessage.newChatMessage;

public static final ChatMessage MSG_RESET = newChatMessage("mymod.reset");
public static final ChatMessage MSG_SPELL = newChatMessage("mymod.spell");
```

## Language file

By now, you may have guessed that we need to add something to language files. Just put the correct translations into your en_US.lang (or whatever language you are making the mod for).

```
mymod.reset=Your magical energy has been reset! OoOoOOo!
mymod.spell=You have successfully performed the ritual of Transformation!
```

Pretty standard... but here's where coloring comes in!

It's extremely simple, since colors are based off of BBCode/HTML.
