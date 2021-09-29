# LunarGdx

## Getting Started

#### How Lunar Works
Lunar works by keeping track of players in their own entity classes. Those players are apart of worlds which keeps track of all players. Each player is responsible for updating their own position. Each player also will handle other player information and pass it along to the world.

[Here](https://github.com/Vrekt/LunarGdx/tree/main/core/src/gdx/examples) you can view a few pre-made examples.

## Components

#### Entities

##### Creating your own Player entity

Lunar comes with a entity that is already defined for you `LunarPlayer`. But if you wish to have more advanced behaviour or customization you can do this by extending `LunarEntityPlayer` or `LunarPlayer`.

Each player entity should extend `LunarPlayer` or `LunarEntityPlayer`.
```java
public class Player extends LunarPlayer {

    public Player() {
        super(scaling, width, height, rotation);
    }

}
```

From here there are a few options you could configure.

- `player.setPositionSendRate(ms)` defines how often to send position updates to the server.
- `player.setVelocitySendRate(ms)` defines how often to send velocity updates to the server.
` `setMoveSpeed(f)` is actually that, set your move speed.

It's as simple as that.

###### Player movement

By default `LunarPlayer` provides a movement system using WASD. If you wish to not use this you **MUST** override the `update()` method.

Player movement is provided via the `move(x, y, rotation)` method or by setting the velocity yourself. Players use Box2d by default, meaning impulses, forces or velocity is used instead of directly setting the position.

```java
    public void doSomething() {
        this.player.move(1.0f, 0.0f, Rotation.FACING_LEFT);
    }
```

The snippet above applies a X velocity of 1.0 and sets the players rotation to left.

Otherwise, you could poll for input every `update()` and apply velocity yourself.
```java
        if (Gdx.input.isKeyPressed(Input.Keys.A)) {
            velocity.set(-moveSpeed, 0f);
            rotation = Rotation.FACING_LEFT;
        } else if (Gdx.input.isKeyPressed(Input.Keys.D)) {
            velocity.set(moveSpeed, 0f);
            rotation = Rotation.FACING_RIGHT;
        }
```

#### Worlds


#### Protocol and Networking


#### Creating a server
