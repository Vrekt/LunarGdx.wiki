# LunarGdx

## Getting Started

#### How Lunar Works
Lunar works by keeping track of players in their own entity classes. Those players are apart of worlds which keeps track of all players. Each player is responsible for updating their own position. Each player also will handle other player information and pass it along to the world.

[Here](https://github.com/Vrekt/LunarGdx/tree/main/core/src/gdx/examples) you can view a few pre-made examples.

## Components

#### Entities

###### Creating your own Player entity

Lunar comes with a entity that is already defined for you `LunarPlayer`. But if you wish to have more advanced behaviour or customization you can do this by extending `LunarEntityPlayer` or `LunarPlayer`.

Each player entity should extend `LunarPlayer`
```java
public class Player extends LunarPlayer {

    public Player() {
        super(scaling, width, height, rotation);
    }

}
```

It's as simple as that.


#### Worlds


#### Protocol and Networking


#### Creating a server
