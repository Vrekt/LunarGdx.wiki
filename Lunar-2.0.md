#### How Lunar Works
Lunar works by keeping track of players and entities within a 'networked' world. Worlds handle updating player logic and position. Each player is responsible for reporting their own position and logic to the network in some cases. 

Lunar uses [Ashley](https://github.com/libgdx/ashley) to manage entities. With this, its easy to manipulate entities and systems within your world!

Lunar is meant for ease of use and convience with lots of configuration options and methods.

##### Basic example(s)
[MultiplayerGameDemo](https://github.com/Vrekt/LunarGdx/tree/main/core/src/gdx/examples/basic)