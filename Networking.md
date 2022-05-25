### Netty
Low level netty networking is kept within `LunarClientServer`. In there you can provide custom bootstrap, adapters, handlers, decoders, encoders, ssl and more.
```java
        // default bootstrap
        final LunarClientServer server = new LunarClientServer(new Lunar(), new LunarProtocol(true), "localhost", 6969);
        // or your own!
        final LunarClientServer server = new LunarClientServer(new Lunar(), new LunarProtocol(true), myBoostrap, "localhost", 6969);
        
        server.setInboundNetworkHandler(MyInboundNetworkHander());
        server.setProtocolDecoder(MyDecoder());
        server.setProtocolEncoder(MyEncoder());
```

`ConnectionProviders` is a way for you to use custom connections extending `AbstractConnection`.
```java
// return a custom connection for each new client.
server.setProvider(channel -> new MyCustomConnection(channel, protocol));
```

By default every connection will be `PlayerConnection`. If you want to use a default connection handler that does some of the work for you, you can use `PlayerConnectionHandler`.
```java
server.setProvider(channel -> new PlayerConnectionHandler(channel, protocol));
```


### Local Player Networking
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

### Protocol
The default protocol is `LunarProtocol`. In the future you will be able to customize it more extensively.

Within `LunarProtocol` you can register your packets and change protocol version or even client/server packet handlers.
```java
        final LunarProtocol protocol = new LunarProtocol(true);
        protocol.registerCustomPacket(999, packet -> {
            doSomething(packet);
        });
        protocol.addClientPacket(998, (in, handler) -> handle);
        // change the handler for a singular packet.
        protocol.changeDefaultClientPacketHandlerFor(997, (in, handler) -> handle);
        protocol.changeDefaultServerPacketHandlerFor(996, (in, handler) -> handle);
```