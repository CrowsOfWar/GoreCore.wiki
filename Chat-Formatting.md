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
Much simpler!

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

It's extremely simple, since colors are based off of BBCode/HTML. Here is an example:
`before [bold]inside[/bold] after`

In this case, the word "inside" is formatted, while the text "before " and " after" are not. This is because, as you may have guessed, "inside" is _inside_ the tag. The tag in this scenario, as you also may have guessed, is the _bold_ tag. So, it would print...

before __inside__ after

Here is a list of all tags included. Most (if not all) are self-explanatory:

tag name | explanation
--- | ---
bold | Bolded text
italic | Italicized text
black | Black text
dark_blue | Dark blue text
dark_green | Green text
dark_aqua | Dark aqua text
dark_red | Red text
dark_purple | Magenta text
gold | Golden text
gray | Light gray text
dark_gray | Darker gray text
blue | Blue text
green | Green text
aqua | Aqua text
red | Light red text
light_purple | Purple text
yellow | Yellow text
white | White text

## Translation arguments

Sometimes, we want to send additional information with the chat message. In the very first example (at the top), the chat message was sent with the XP and mob name.

If you are have experience modding, you should remember that this is actually possible in vanilla chat. When you create a `ChatFormatTranslation`, there is an Object varargs parameter which contains what you want to send, and in the language file, you would use a [format string](https://docs.oracle.com/javase/7/docs/api/java/util/Formatter.html#syntax) to format it. However, since GoreCore tries to simplify things, you don't need to use format strings (unless you want to).

The ChatMessage way of doing this is to declare the names of each argument - _in proper order_ - when first creating the ChatMessage instance. Then, when you call `ChatMessage#send`, you include the values for those arguments you want to send _in the same order_.

Here is an example.

```java
// creating message
public static final ChatMessage MSG_GREET = ChatMessage.newChatMessage("mymod.greetPlayer", "playerName");
                                 _____________________________________________________________/
                               /                                                             /
// sending message            V                                                             /
MSG_GREET.send(player, player.getName());                                                  /
                                      ____________________________________________________/
                                    /
// lang file                       V
mymod.greetPlayer=Hello, [bold]${playerName}[/bold]!//corresponds to 

```

See how the arguments must correspond to the actual sent values?

## Overview so far

Now, you know the basics of getting colored chat in GoreCore.