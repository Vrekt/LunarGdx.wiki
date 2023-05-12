Worlds are what provides alot of multiplayer functionality in Lunar. Worlds handle keeping track of players, entities and more.

## LunarWorld
`LunarWorld` is an interface providing most functions a world will need. Players and entities alike will have a reference to the current world they are in.

There is a default implementation provided for you already called `AbstractGameWorld`, if you wish to use it. `AbstractGameWorld` handles keeping track of the box2d world, entities, players, entity engine, and a few other things.

### Create your own world
When creating your own world you have three options, implement all the methods within `LunarWorld` to suit your needs, extend `AbstractGameWorld` for a quick start, or extend `WorldAdapter` which is just a default implementation of `AbstractGameWorld`

`AbstractGameWorld` has two types parameters within it. A network player that extends `LunarNetworkEntityPlayer` and all other regular entities that extend `LunarEntity`.

With this, the game world can keep track of entities and players using your own custom types, without any extra needed work. 

Now, lets create our own custom world that extends `AbstractGameWorld` and implements our custom entity types.
```java
public final class ExampleWorld extends AbstractGameWorld<MyNetworkPlayer, MyNetworkEntity> {}
```
With that all players will be the type `MyNetworkPlayer` and all entities will be the type `MyNetworkEntity`.

Or, if you wish to use the default player and entity types you can simply extend `WorldAdapter`.

Now, lets setup the constructor for our world.
```java
    private final MyPlayer player;
    public MultiplayerGameWorld(PlayerSupplier playerSupplier, MyPlayer player, World world, WorldConfiguration configuration, Engine engine) {
        super(playerSupplier, world, configuration, engine);
        this.player = player;
    }
```

The class `PlayerSupplier` is a simple `Supplier` that will provide the internals with your local player. It is recommended to also have your local player defined in your class simply because you won't have to rely on the `PlayerSupplier` which is typed with `LunarEntityPlayer` and not whatever your custom player type is.

`World` is simply your own box2d world. For example `new World(Vector2.ZERO, true);`.

`Engine` is your own entity engine, in my game I use a `PooledEngine`

You may also want to set the world spawn at this stage for new network players.
```java
world.setWorldSpawn(someVector2);
```

### World configuration
You can define a new world configuration by:
```java
this.configuration = new WorldConfiguration();
```

`WorldConfiguration` contains many config options for how the world behaves.
- **handlePhysics:** if the world will handle physics within box2d.
- **updatePlayer:** if the world will update the local player.
- **updateNetworkPlayers:** if the world will update network players.
- **updateEntities:** if the world will update entities
- **updateEngine:** if the world will update the entity engine
- **velocityIterations:** box2d velocityIterations
- **positionIterations:** box2d positionIterations
- **stepTime:** box2d step time.
- **maxFrameTime:** max frame time allowed.
- **worldScale:** world scaling

### Updating your world
Worlds need to be updated every frame of your game:
```java
world.update(delta);
```

This will also step the physics simulation. Depending on your `WorldConfiguration` certain things will be updated once that is called, for example players and entities.

You also have the option to step the box2d physics yourself if you wish
```
world.stepPhysicsSimulation(delta);
```

### Entities and players
Players and entities are managed with a `ConcurrentMap` and use ints as their IDs. Here are a few convenient methods for retrieving players and entities alike.

**Check if an entity or player exist**
```java
if (world.hasPlayer(1)) {doSomething();}
//
if(world.hasEntity(2)) {doSomething();}
```

**Get a player**
```java
world.getPlayer(1).doSomething();
```

### Spawning entities and adding players.
Once your world is created your local player's box2d body should be defined before starting your game. You can do this yourself or use this method:
```java
myPlayer.defineEntity(world, x, y);
```

This will create a `DynamicBody` with a square shape and set their position to the provided `x` and `y`.

Your local player does not need to be spawned into the world unlike other network players and entities. But you should tell the player their world.
```java
player.setWorldIn(myWorld);
player.setInWorld(true);
```

With that, should another player join the game you should spawn them in the world.
```java
player.spawnInWorld(networkPlayer, x, y);
//or
player.spawnInWorld(networkPlayer);
```

The ladder will instead pick the world spawn as their starting position (which by default is 0, 0)

Similarly entities are the same way.
```java
entity.spawnInWorld(entity, x, y);
//or
entity.spawnInWorld(entity);
```

#### Removing players and entities
When removing players and entities you should use the world for this instead of a player or entities `removeFromWorld` method.

```java
world.removePlayerFromWorld(id);
//
world.removeEntityFromWorld(id);
```

### Example
A [demo example](https://github.com/Vrekt/LunarGdx/tree/main/core/src/gdx/examples/basic)

Or, my own [game](https://github.com/Vrekt/OasisGame)
 