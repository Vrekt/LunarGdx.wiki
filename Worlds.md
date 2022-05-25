Worlds are a core part of Lunar. Worlds keep track of players and entities within the client and server.

## Lunar World
`LunarWorldSkeleton` is the bare bones world for only basic logic. `LunarWorld` is a full fledged world that extends `LunarWorldSkeleton`.

### Defining a new LunarWorld
You can use `WorldAdapter` as base or start from scratch.
```java
public final class MultiplayerGameWorld extends WorldAdapter {}
```

Otherwise, you can extend `LunarWorld` and define entity definitions
```java
public final class MultiplayerGameWorld extends LunarWorld<DemoPlayer, LunarPlayerMP, LunarEntity> {
}
```
parameters:
- 1: The first parameter is your local player.
- 2: The second parameter is which implementation to use for MP players.
- 3: The third parameter is which implemented to use for all entities/

**You can define any custom entity you want as long as it extends `LunarEntityPlayer` and `LunarEntity` respectively.**

Here is my implementation in my own game:
```java
public abstract class OasisWorld extends LunarWorld<OasisPlayerSP, OasisNetworkPlayer, LunarEntity> implements InputProcessor {}
```
*You can find my game [here](https://github.com/Vrekt/OasisGame)*

### Configuration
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


You can also define all of these properties within the constructor for `LunarWorld`

### Updating and rendering
```java
world.update(delta);
```
To render you must implement that yourself but the method is there to override.
```java
world.render(batch, delta);
```

Step physics simulation yourself
```
world.stepPhysicsSimulation(delta);
```

### Collision listener
There is a default collision listener so you can disable player collision with other players. You must enabled `ignorePlayerCollisions` within your player classes.
```java
world.addDefaultPlayerCollisionListener();
```

### Add systems
LunarWorld uses ashley ECS, as such the world supports engines and systems. The included entity engine within the world is always `PooledEngine`.

`LunarWorld` contains one default system which is an entity movement one. You can enable it by
```java
world.addWorldSystems();
```

Otherwise you can access the engine directly and add your own
```java
world.getEngine().addSystem(MySystem());
```

Here is an example of one of my custom systems. It keeps track of a dialog animation state for an entity.
```java
public final class EntityInteractableAnimationSystem extends IntervalSystem {

    private final Engine engine;
    private final OasisPlayerSP player;

    private final Family family;
    private final ComponentMapper<EntityPositionComponent> positionMapper;
    private final ComponentMapper<EntityDialogComponent> dialogMapper;

    public EntityInteractableAnimationSystem(OasisPlayerSP player, Engine engine) {
        super(1);
        this.engine = engine;
        this.player = player;

        this.family = Family.all(
                EntityDialogComponent.class,
                EntityPositionComponent.class,
                EntityPropertiesComponent.class).get();
        this.positionMapper = ComponentMapper.getFor(EntityPositionComponent.class);
        this.dialogMapper = ComponentMapper.getFor(EntityDialogComponent.class);
    }

    @Override
    protected void updateInterval() {
        for (Entity entity : engine.getEntitiesFor(family)) {
            // re-calculate distance to player, ONLY if they are in view
            final EntityDialogComponent component = dialogMapper.get(entity);
            if (component.isInView && component.drawDialogAnimationTile) {
                // TODO: This is going to be changing
                component.distanceFromPlayer = player.getPosition().dst2(positionMapper.get(entity).position);
                component.currentDialogFrame = component.currentDialogFrame >= 3 ? 1 : component.currentDialogFrame + 1;
            }
        }
    }
}
```

### Entities
Internally entities are managed within a `ConcurrentHashMap` and use integer entity IDs.

**Check if a network player exists**
```java
if (hasNetworkPlayer(1)) {}
```

**Get a network player**
```java
getNetworkPlayer(1);
```

**Add or remove entities**
```java
world.spawnEntityInWorld(myEntity, x, y);
```
You can also directly spawn entities in any world with `spawnEntityInWorld` method within `LunarEntity`.

```java
getWorldIn().removeEntityInWorld(getWorldIn().getNetworkPlayer(1));
```

### Dispose
```
world.dispose();
```

### Example
You can check out how my world works with Lunar [here](https://github.com/Vrekt/OasisGame/blob/main/core/src/main/java/me/vrekt/oasis/world/OasisWorld.java)
 