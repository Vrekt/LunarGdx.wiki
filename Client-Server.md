The client server is how the local client communicates with the remote server. Creating a local server is very easy.

```java
        // initialize our default protocol and connect to the remote server,
        final LunarProtocol protocol = new LunarProtocol(true);
        final LunarClientServer server = new LunarClientServer(protocol, "localhost", 6969);
        // there are a few methods for connecting.  
        // 1. final boolean result = server.connectNoExceptions() -> sync, exception is printed if any
        // 2. server.connect(); -> sync
        // 3. server.connectAsync() -> async

        // failed to connect, so exit() out.
        if (server.getConnection() == null || !result) {
            exit();
        }
```

You can provide your own protocol encoders and decoders, as-well as ChannelHandlers.
```java
server.setInboundNetworkHandler(new AdvancedNetworkHandler());
```
```java
server.setProtocolDecoder(myDecoder);
server.setProtocolEncoder(myEncoder);
```

With this a `PlayerConnection` is created.

You can specify your handlers with the default `PlayerConnection` without having to create your own implmentation.
```java
// register two simple handlers.
connection.registerHandlerSync(ConnectionHandlers.JOIN_WORLD, packet -> handleWorldJoin(((SPacketJoinWorld) packet)));
connection.registerHandlerSync(ConnectionHandlers.CREATE_PLAYER, packet -> handlePlayerJoin((SPacketCreatePlayer) packet));
// etc...
```

You can also provide your own connection class so you can handle other network logic yourself.

```java
// do this before connecting!
server.setProvider(channel -> new MyCustomConnection(channel, protocol));
// then...
final MyCustomConnection connection = (MyCustomConnection) server.getConnection();
```

If you want Lunar to do some of the work for you, you can use `PlayerConnectionHandler`.
```java
        // initialize our default protocol and connect to the remote server,
        final LunarProtocol protocol = new LunarProtocol(true);
        final LunarClientServer server = new LunarClientServer(new Lunar(), protocol, "localhost", 6969);
        // set provider because we want {@link PlayerConnectionHandler}
        server.setProvider(channel -> new PlayerConnectionHandler(channel, protocol));
        final boolean result = server.connectNoExceptions();

        // failed to connect, so exit() out.
        if (server.getConnection() == null || !result) {
            throw new UnsupportedOperationException("No server.");
        }

        // then..
        final PlayerConnectionHandler connection = (PlayerConnectionHandler) server.getConnection();
        player.setConnection(connection);
```

Using `PlayerConnectionHandler` allows you to choose what you want Lunar to handle. All options are disabled by default.
```java
        connection.enableOptions(
                ConnectionOption.HANDLE_PLAYER_POSITION,
                ConnectionOption.HANDLE_PLAYER_VELOCITY,
                ConnectionOption.AUTHENTICATION,
                ConnectionOption.HANDLE_PLAYER_FORCE);
```

Using the configuration above, allows Lunar to handle player positions, velocity, basic authentication and player forces.

Ensure you tell your local player their connection.
```java
player.setConnection(connection);
```

That is all the setup required for the local server, you can now start sending packets. At this point you may want to join a server world for example.
```java
// world must exist server side
player.getConnection().joinWorld("TutorialWorld", player.getName());
```
