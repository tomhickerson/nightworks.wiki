### How do I generate a random roll in the game?
If you take a look at `DB.java`, you'll see where the random numbers are generated: use `number_range(x, y)` and `number_percent()` for most of your work and you should be fine.

### How is player data stored?
Player data is stored in a directory created upon startup, lib/players.  

Once the game is started and a player logs in, the data is stored in an object called `Nightworks.CHAR_DATA`.

### How do I send a message to a player in the game?

### How do I modify the message of the day, custom greetings, etc?

### How do I create a new area or room in the game?

### How do I create an admin user for the game?
There is no admin player provided with this game, but you can create your own by generating a chanacted and then either a) manually update the file so that you are level 100, or b) copy over another player file from a ROM-compatable MUD, like [this one](https://github.com/DikuMUDOmnibus/ROM/blob/master/player/Thanos).  Also see the comments on the [Anatolia Mud Page](https://github.com/DikuMUDOmnibus/AnatoliaMUD/tree/4b2fcd1e670bbb86f8ae235ff447d7d626449582).