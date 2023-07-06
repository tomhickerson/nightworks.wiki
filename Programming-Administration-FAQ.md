### How do I generate a random roll in the game?
If you take a look at `DB.java`, you'll see where the random numbers are generated: use `number_range(x, y)` and `number_percent()` for most of your work and you should be fine.

### How is player data stored?
Player data is stored in a directory created upon startup, lib/players.  

Once the game is started and a player logs in, the data is stored in an object called `Nightworks.CHAR_DATA`.  Note that `CHAR_DATA` also contains an object called `PC_DATA`; this is how the system differentiates between mobiles/NPCs and actual player characters.  If you are adding or modifying attributes you'll probably want to update the `PC_DATA` object, but that is entirely up to you.

### How do I send a message to a player in the game?

### How do I modify the message of the day, custom greetings, etc?
Most of the text shown to players is in the .are files under lib/areas; `nightworks.are` contains most of the initial announcements and greetings as help texts.  Note that I have created a few greetings pages that are selected at random; I highly recommend using the ASCII Art Generator page located [here](https://patorjk.com/software/taag/#p=display&f=Graffiti&t=Type%20Something%20).

### How do I add or modify text colors in the messages?
Essentially we've coopted the `{` symbol, so if you see some text like `{Wwhite words{x`, for example, that changes the text to bright white color with the `{W`, and then back to default with the `{x`.

To add new colors, check out `Telnet.java`, and a helpful resource has been this text on [ANSI codes](https://gist.github.com/fnky/458719343aabd01cfb17a3a4f7296797) in general.

### How do I create a new area or room in the game?

### How do I create an admin user for the game?
There is no admin player provided with this game, but you can create your own by generating a chanacted and then either a) manually update the file so that you are level 100, or b) copy over another player file from a ROM-compatable MUD, like [this one](https://github.com/DikuMUDOmnibus/ROM/blob/master/player/Thanos).  Also see the comments on the [Anatolia Mud Page](https://github.com/DikuMUDOmnibus/AnatoliaMUD/tree/4b2fcd1e670bbb86f8ae235ff447d7d626449582).