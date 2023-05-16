Lunar uses [Ashley](https://github.com/libgdx/ashley) as an ECS. All entities within Lunar are prefixed with `Lunar`

## Default Entity Components
* EntityPropertiesComponent
  * Stores data about an entities size, entity ID, name, health, moving speed, etc.
* EntityTextureComponent
  * Basic convenience functions for storing `Texture`s and `TextureRegion`s
  * Only present if added or an entity implements `LunarTexturedEntity` or extends `AbstractLunarTexturedEntity`
* EntityPositionComponent
  * Contains the entities current position, previous position, and, interpolated position.
* EntityVelocityComponent
  * Contains the entities current velocity and force being applied.

You can access any of these components by using `GlobalEntityMapper`. As such, you can also add any of your custom components with:
```java
myEntity.getEntity().add(myComponent);
```

## Entity Structure
All entities implement or extend `LunarEntity`. `LunarEntity` is an interface that does not provide an implementation. However, there is a default implementation provided for you if you wish to use it.

### LunarEntity
Default implementation is `AbstractLunarEntity`

Basic implementation of an entity with a ashley Entity instance, a box2d body and a world the entity is current in, amongst a few other things.

### LunarTexturedEntity
Default implementation is `AbstractLunarTexturedEntity`

Provides methods for storing textures, texture regions, sprites and current drawing/texture states.

### LunarEntityPlayer
Default implementation is `AbstractLunarEntityPlayer`

The base of any player. Provides methods for spawning players, network connections and a few configuration options. When creating your own local player you could to extend `AbstractLunarEntityPlayer` or `Player`

### LunarEntityNetworkPlayer
Default implementation is `AbstractLunarEntityNetworkPlayer`

Provides mostly interpolation logic for a network player. When creating your own player that is another player in the game you could extend `AbstractLunarEntityNetworkPlayer` or `NetworkPlayer`

...

With players, an 'adapter' is provided as-well that is just a class that extends one of the player implementations and has a few convenient methods.

These are `Player` and `NetworkPlayer`.

So with creating your own custom entities you may extend any of those default implementations which do a large amount of the work for you. Below is an example of a custom player that does a few extra things.
```java
public final class DemoPlayer extends Player {

    public DemoPlayer(boolean initializeComponents, TextureRegion playerTexture) {
        super(initializeComponents);

        setMoveSpeed(6.0f);
        setNetworkSendRateInMs(10, 10);
        disablePlayerCollision(true);
        setMoving(true);
        setNetworkSendRateInMs(10, 10);
        disablePlayerCollision(true);

        // default player texture
        addRegion("player", playerTexture);

        // default player configuration
        setSize(16, 16, (1 / 16.0f));
    }

    @Override
    public void update(float delta) {
        super.update(delta);
    }

    @Override
    public void pollInput() {
        setVelocity(0.0f, 0.0f);

        if (Gdx.input.isKeyPressed(Input.Keys.W)) {
            setAngle(0f);
            setVelocity(0.0f, getMoveSpeed());
        } else if (Gdx.input.isKeyPressed(Input.Keys.S)) {
            setAngle(1f);
            setVelocity(0.0f, -getMoveSpeed());
        } else if (Gdx.input.isKeyPressed(Input.Keys.A)) {
            setAngle(2f);
            setVelocity(-getMoveSpeed(), 0.0f);
        } else if (Gdx.input.isKeyPressed(Input.Keys.D)) {
            setAngle(3f);
            setVelocity(getMoveSpeed(), 0.0f);
        }
    }

    @Override
    public void render(SpriteBatch batch, float delta) {
        batch.draw(getRegion("player"), getInterpolatedPosition().x, getInterpolatedPosition().y, getScaledWidth(), getScaledHeight());
    }

    @Override
    public void spawnInWorld(LunarWorld world, Vector2 position) {
        super.spawnInWorld(world, position);
        body.setFixedRotation(true);
    }
}
```

### Custom box2d bodies with players
When creating joining a world you should first define the players body before continuing.
```java
player.defineEntity(this.getEntityWorld(), posX, posY);
```

By default a simple square body is created for the entity when spawning them in a world. You can override and provide your own custom implementation by using `EntityBodyHandler`. When implementing this class you can provide your own `Body` context with however you wish to configure it.

As an example, here is the default implementation to give you an idea.
```java
public class EntityBodyCreator implements EntityBodyHandler {

    private BodyDef definition;
    private FixtureDef fixture;
    private boolean hasSetFixedRotation, hasSetDensity;
    private boolean fixedRotation;
    private float density;

    @Override
    public void setBodyDefinition(BodyDef definition) {
        this.definition = definition;
    }

    @Override
    public void setFixtureDefinition(FixtureDef definition) {
        this.fixture = definition;
    }

    @Override
    public void setHasFixedRotation(boolean fixedRotation) {
        this.hasSetFixedRotation = true;
        this.fixedRotation = fixedRotation;
    }

    @Override
    public void setDensity(float density) {
        this.hasSetDensity = true;
        this.density = density;
    }

    @Override
    public void resetDefinition() {
        definition = null;
        fixture = null;
    }

    @Override
    public Body createBodyInWorld(World world, float x, float y, EntityPropertiesComponent configuration) {
        if (definition == null) {
            definition = new BodyDef();
            definition.type = BodyDef.BodyType.DynamicBody;
        }

        if (this.fixture == null)
            this.fixture = new FixtureDef();

        if (hasSetFixedRotation) {
            definition.fixedRotation = fixedRotation;
        }

        definition.position.set(x, y);

        final Body body = world.createBody(definition);
        PolygonShape shape = null;

        if (fixture.shape == null) {
            shape = new PolygonShape();
            shape.setAsBox(configuration.getScaledWidth() / 2f, configuration.getScaledHeight() / 2f);
            fixture.shape = shape;
            if (!hasSetDensity) {
                fixture.density = 1.0f;
            } else {
                fixture.density = density;
            }
        }

        body.createFixture(fixture);
        if (shape != null) shape.dispose();
        return body;
    }
}
```

Once you have created your own implementation you can tell the entity to use it by this method:
```java
myEntity.setBodyHandler(handler);
```
You should do this once an entity is created, maybe in the constructor, before spawning them or anything.

## A basic run-down of a few methods included within entities
#### You can access any position, previous, or interpolated like such:
```java
entity.getPosition();
//
entity.getPreviousPosition();
//
entity.getInterpolatedPosition();
```

When setting a position its best to use the method `setPosition`. When using this method you have the option to `transform`. If the entity has a box2d `Body` then setting the parameter `transform` to true will call the following method on the box2d `Body`
```java
body.setTransform(body.setTransform(position, getAngle()));
```
**You may wish to override this to change the behaviour.**

Otherwise the method will simply set the `Vector2` position to the one you provided if no body is present or `transform` is false.

#### Interpolating
You can interpolate a entities position by using the method `interpolate` which provides a few methods:
```java
public void interpolatePosition()
//
public void interpolatePosition(float alpha)
//
public void interpolatePosition(Interpolation interpolation, float alpha)
```

You can use these methods to customize which interpolation method to use and the smoothing/alpha. You may wish to override these as-well for your own custom implementation.

#### A few other things
```java
// get world in
myEntity.getWorldIn();
// is in world?
myEntity.isInWorld();
// entity Id
myEntity.getEntityId();
// entity name
myEntity.getName();
```

This is not all the methods included in entities classes and I encourage you to take a look at them as there are many. Each of them is well documented.

## Networking
You can register custom handlers within `PlayerConnection` and its classes that extend from it.

#### Register async handler

When the packet is accepted it will be on a network thread.
```java
        connection.registerHandlerAsync(ConnectionOption.HANDLE_WORLD_INVALID, packet -> {
            // I'm on a network thread!
        });
```

#### Register sync handler

When the packet is accepted `Gdx.app.postRunnable` and packet is passed through
```java
        connection.registerHandlerSync(ConnectionOption.HANDLE_WORLD_INVALID, packet -> {
            // packet is now being accepted on the main thread!
        });
```

#### AbstractConnection
`AbstractConnection` contains a few methods for convience, here a few but not ALL.
```java
player.getConnection().joinWorld("TutorialWorld", player.getName());
```
```java
 player.getConnection().setUsername("NewUsername");
```
```java
player.getConnection().updatePosition();
player.getConnection().updateVelocity();
```

If you need to send a packet:
```java
// immediate
player.getConnection().sendImmediately(new CPacketSetProperties(id, name));
// packet is queued
player.getConnection().send(new CPacketSetProperties(id, name));
```

You can customize the interval for when the queue is cleared (in milliseconds) with:
```
player.getConnection().setUpdateInterval(50);
```

#### Custom Packets
You can register custom packets
```java
        player.getConnection().registerPacket(90123, new PacketFactory<Packet>() {
            @Override
            public Packet create(ByteBuf in) {
                return new MyPacket(in);
            }
        }, packet -> {
            handleMyPacket(packet);
        });
```

#### Options and handlers
When enabling an option within `PlayerConnectionHandler` this will allow Lunar to handle those packets in the default way.
```java
// enable options we want Lunar to handle by default.
connection.enableOptions(
    ConnectionOption.HANDLE_PLAYER_POSITION,
    ConnectionOption.HANDLE_PLAYER_VELOCITY,
    ConnectionOption.HANDLE_AUTHENTICATION,
    ConnectionOption.HANDLE_PLAYER_FORCE);
```

With handlers you can choose how they are handled.
```java
connection.registerHandlerSync(ConnectionOption.HANDLE_JOIN_WORLD, packet -> handle((SPacketJoinWorld) packet));
```

#### Handling joining worlds and other players
In our own `LunarWorld` implementation (I extend `WorldAdapter`) I have a method to handle when the local player is allowed to join a world.
```java
public void handleWorldJoin(SPacketJoinWorld world);
```

Here is the full implementation I use in the example. I define our entity and spawn it into the world.
```java
 public void handleWorldJoin(SPacketJoinWorld world) {
        Gdx.app.log(MultiplayerIntroductionGame.TAG, "Joining local-world: " + world.getWorldName() + ", entity ID is " + world.getEntityId());

        // set our player's entity ID from world packet.
        player.setEntityId(world.getEntityId());
        // spawn local player in world
        player.defineEntity(this.getEntityWorld(), 0.0f, 0.0f);
        // tell the server we are good to go.
        player.getConnection().updateWorldLoaded();
        player.setInWorld(true);
        player.setWorldIn(this);
        game.ready = true;
    }
```

With that we set the players entity ID, name, and world in. We then tell the server the world is loaded and we are good to go, we also tell the main game loop we are ready.

We also do not wanna use `spawnInWorld` because worlds don't support spawning of the local player, since that is given the player is apart of the world.

And then to register this handler:
```java
connection.registerHandlerSync(ConnectionOption.HANDLE_JOIN_WORLD, packet -> world.handleWorldJoin((SPacketJoinWorld) packet));
```

Now for other network players joining the world:
```java
 public void handlePlayerJoin(SPacketCreatePlayer packet) {
        Gdx.app.log(MultiplayerIntroductionGame.TAG, "Spawning new player " + packet.getUsername() + ":" + packet.getEntityId());

        final NetworkPlayer player = new NetworkPlayer(true);
        // load player assets.
        player.addRegion("player", game.getTexture());
        player.disablePlayerCollision(true);
        player.setProperties(packet.getUsername(), packet.getEntityId());
        // set your local game properties
        player.setSize(16, 16, (1 / 16.0f));
        // spawn player in your local world.
        player.spawnInWorld(this);
    }
```

With this we don't need to call `defineEntity` because that is done for us in the default implementation. Here we use `spawnInWorld` because this is a separate player that needs to be tracked. Now we need to register the handler:
```java
connection.registerHandlerSync(ConnectionOption.HANDLE_PLAYER_JOIN, packet -> world.handlePlayerJoin((SPacketCreatePlayer) packet));
```

With this we can add our last step which is removing players that leave the world.
```java
public void handlePlayerLeave(SPacketRemovePlayer packet) {
        Gdx.app.log(MultiplayerIntroductionGame.TAG, "Player " + packet.getEntityId() + " left.");
        getPlayer(packet.getEntityId()).dispose();
        removePlayerInWorld(packet.getEntityId());
    }
```

And finally register that handler.
```java
connection.registerHandlerSync(ConnectionOption.HANDLE_PLAYER_LEAVE, packet -> world.handlePlayerLeave((SPacketRemovePlayer) packet));
```

### Disposing
```java
entity.dispose();
```

