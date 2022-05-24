The client server is how the local client communicates with the remote server. Creating a local server is very easy.

```java
        // initialize our default protocol and connect to the remote server,
        final LunarProtocol protocol = new LunarProtocol(true);
        final LunarClientServer server = new LunarClientServer(new Lunar(), protocol, "localhost", 6969);
        server.connect().join();

        // failed to connect, so exit() out.
        if (server.getConnection() == null) {
            throw new UnsupportedOperationException("No server.");
        }
```

With this a `PlayerConnection` is created. You can also provide your own connection class so you can handle your network logic yourself.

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
        server.connect().join();

        // failed to connect, so exit() out.
        if (server.getConnection() == null) {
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
