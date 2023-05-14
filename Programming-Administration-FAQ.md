How do I generate a random roll in the game?

### How is player data stored?
Player data is stored in a directory created upon startup, lib/players.  There is no admin player provided with this game, but you can create your own by generating a chanacted and then either a) manually update the file so that you are level 100, or b) copy over another player file from a ROM-compatable MUD, like [this one](https://github.com/DikuMUDOmnibus/ROM/blob/master/player/Thanos).

Once the game is started and a player logs in, the data is stored in an object called `Nightworks.CHAR_DATA`.

How do I send a message to a player in the game?

How do I modify the message of the day, custom greetings, etc?

How do I create a new area or room in the game?

How do I create an admin user for the game?