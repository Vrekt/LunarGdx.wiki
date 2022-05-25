Lunar uses (Ashley)(https://github.com/libgdx/ashley) as an ECS. All entities within Lunar are prefixed with `Lunar`

## Components
There are default entity components within Lunar.

```
**EntityConfigurationComponent**
Stores information about with, height and scaling of the entity.
```
```
**EntityTextureComponent**
Stores textures and texture regions by name in a HashMap.
```
```
**EntityInstanceComponent**
Stores the current LunarWorld the player is in.
```
```
**EntityPositionComponent**
Stores player position.
```
```
**EntityVelocityComponent**
Stores player velocity.
```
```
**EntityPropertiesComponent**
Stores player ID, name, speed, health, and if they are moving.
```

**You can access any of these  components by using `GlobalEntityMapper`**

## Entities
```
**LunarEntity**
LunarEntity will store the Ashley entity instance, a box2d body, rotation and move speed values.
```

**Within `LunarEntity` you can access every component with methods. It is a basic entity with no other logic.**

```
**LunarTextureEntity**
Utilizies the EntityTextureComponent and has methods to access that.
```
```
**LunarAnimatedEntity**
Stores current animation states.
```
```
**LunarEntityPlayer**
The base of local and MP players.
```

**`LunarEntityPlayer` contains logic for input handling, box2d body config, network connection, network config and methods which allow you spawn the player within a world.**

```
**LunarNetworkEntityPlayer**
The base of MP player.
```

**`LunarNetworkEntityPlayer` contains network, de-sync, interpolation, movement and velocity logic. This class already handles position, velocity, and forces by it-self.**

```
**LunarPlayer**
The basic implementation of `LunarEntityPlayer`. Contains velocity and input logic. You can use this as a base for your local player entities.
```
```
**LunarPlayerMP**
The basic implementation of LunarNetworkEntityPlayer.
```

### Initialize your local player
**When initializing your player you should specify a few basic config options. For example:**
```java
        setMoveSpeed(6.0f);
        setFixedRotation(false);
        setHasMoved(true);
        setNetworkSendRatesInMs(10, 10);
        setIgnorePlayerCollision(true);

        // simple texture for test 
        putRegion("player", playerTexture);

        // default player configuration
        setConfig(16, 16, (1 / 16.0f));
```

### How to configure your local player
`LunarEntityPlayer` has various methods for configuring how your player is, for example changing the box2d body definition.
```java
        // for example
        setFixedRotation(true);
        definition = new BodyDef();
        definition.type = BodyDef.BodyType.KinematicBody;
        definition.angle = 6f;

        fixture = new FixtureDef();
        fixture.density = 5.0f;

        // you can also use this instead.
        setDensity(5.0f);
        setVelocitySendateMs(10); // set velocity packet send rate in ms.
        setPositionSendRateMs(10); // set position packet send rate in ms.
```


### LunarEntityPlayer structure
You can access previous, current and interpolated positions at any time.
```java
player.getPosition();
player.getVelocity();
player.getPrevious();
player.getInterpolated();
// or set your position with transform
// not recommended but is neccessary to force position change.
// 'true' indicates to force change/transform.
player.setPosition(0, 0, true); 

// you can also force position change while changing velocity as-well!
player.setVelocity(0.0, 1.0, true);
```

### Default components
These are the default components for a `LunarEntity`. You can add or remove them anytime or
```java
// tells the entity to NOT initialize components
new MyLunarEntity(false);
```

Otherwise these are the default components:
```java
        entity.add(new EntityPropertiesComponent());
        entity.add(new EntityPositionComponent());
        entity.add(new EntityVelocityComponent());
        entity.add(new EntityInstanceComponent());
        entity.add(new EntityConfigurationComponent());
```

### Add additonal components
You can access the ashley entity object within each of the entity classes.
```java
entity.add(new MyComponent());
```

### Networking
You can register custom handlers within `PlayerConnection` and its classes that extend from it.

**Register async handler**
When the packet is accepted it will be on a network thread.
```java
        connection.registerHandlerAsync(ConnectionOption.HANDLE_WORLD_INVALID, packet -> {
            // I'm on a network thread!
        });
```

**Register sync handler**
When the packet is accepted `Gdx.app.postRunnable` and packet is passed through
```java
        connection.registerHandlerSync(ConnectionOption.HANDLE_WORLD_INVALID, packet -> {
            // packet is now being accepted on the main thread!
        });
```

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
        player.getConnection().sendImmediately(new CPacketSetProperties("hey"));
        // packet is queued
        player.getConnection().send(new CPacketSetProperties("hey"));
```

You can customize the interval for when the queue is cleared with:
```
        // in milliseconds
        player.getConnection().setUpdateInterval(50);
```

You can register custom packets
```java
        player.getConnection().registerPacket(90123, new PacketFactory<Packet>() {
            @Override
            public Packet create(ByteBuf in) {
                // create packet from ByteBuf in
                return null;
            }
        }, packet -> {
            // handle packet.
        });
```

### Code Snippets
**Handle a world join request that was accepted by the server.**
```java
        connection.registerHandler(ConnectionOption.HANDLE_JOIN_WORLD, packet -> {
           // execute network operations back on the main thread.
            Gdx.app.postRunnable(() -> {
            // set our player's entity ID from world packet.
            player.setEntityId(world.getEntityId());
            // spawn local player in world
            player.spawnEntityInWorld(this, 0.0f, 0.0f);
            // load into the world!
            // tell the server we are good to go.
            player.getConnection().updateWorldLoaded();

            // etc...
            game.ready = true;
        }); 
        });
```

**Spawn a network player within your world.**
```java
        final LunarPlayerMP player = new LunarPlayerMP(true);
        // load player assets.

        player.setIgnorePlayerCollision(true);
        player.getProperties().initialize(packet.getEntityId(), packet.getUsername());
        // set your local game properties
        player.setConfig(16, 16, (1 / 16.0f));
        // spawn player in your local world.
        player.spawnEntityInWorld(this.player.getWorldIn(), packet.getX(), packet.getY());
```

**Handle players leaving within your world.**
```java
        connection.registerHandler(ConnectionOption.HANDLE_PLAYER_JOIN, packet -> {
            if (hasNetworkPlayer(packet.getEntityId())) {
            removeEntityInWorld(packet.getEntityId(), true);
            }
        });
```

**Basic input handling**
```java
        setVelocity(0.0f, 0.0f, false);

        if (Gdx.input.isKeyPressed(Input.Keys.W)) {
            rotation = 0f;
            setVelocity(0.0f, moveSpeed, false);
        } else if (Gdx.input.isKeyPressed(Input.Keys.S)) {
            rotation = 1f;
            setVelocity(0.0f, -moveSpeed, false);
        } else if (Gdx.input.isKeyPressed(Input.Keys.A)) {
            rotation = 2f;
            setVelocity(-moveSpeed, 0.0f, false);
        } else if (Gdx.input.isKeyPressed(Input.Keys.D)) {
            rotation = 3f;
            setVelocity(moveSpeed, 0.0f, false);
        }
```

**Example configuration**
```java
        setMoveSpeed(6.0f);
        setFixedRotation(false);
        setHasMoved(true);
        setNetworkSendRatesInMs(10, 10);
        setIgnorePlayerCollision(true);

        // default player texture
        putRegion("player", playerTexture);

        // default player configuration
        setConfig(16, 16, (1 / 16.0f));
```

