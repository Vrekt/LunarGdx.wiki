A (somewhat) concise tutorial on how to get up and running quick. You can check out a pre-made example I use for testing [here](https://github.com/Vrekt/LunarGdx/tree/main/core/src/gdx/examples/basic)

### Step 1
You can start by defining your custom player. You can either use `LunarPlayer` or extend that and have your own implementation.

In the example below I add a few cases for handling movement logic, a few configuration options, and rendering.
```java
public final class MyPlayer extends LunarPlayer {

    public MyPlayer(boolean initializeComponents, TextureRegion playerTexture) {
        super(initializeComponents);

        setMoveSpeed(6.0f);
        setHasMoved(true);
        setNetworkSendRatesInMs(10, 10);
        setIgnorePlayerCollision(true);

        // default player texture
        putRegion("player", playerTexture);

        // default player configuration
        setSize(16, 16, (1 / 16.0f));
    }

    @Override
    public void update(float delta) {
        super.update(delta);
    }

    @Override
    public void pollInput() {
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
        } else if (Gdx.input.isKeyPressed(Input.Keys.I) && !instance) {
            instance = true;
            getConnection().sendImmediately(new CPacketEnterInstance(22));
        }

    }

    @Override
    public void render(SpriteBatch batch, float delta) {
        batch.draw(getRegion("player"), getInterpolated().x, getInterpolated().y, getWidthScaled(), getHeightScaled());
    }

    @Override
    public <P extends LunarEntityPlayer, N extends LunarNetworkEntityPlayer, E extends LunarEntity> void spawnEntityInWorld(LunarWorld<P, N, E> world, float x, float y) {
        super.spawnEntityInWorld(world, x, y);
        body.setFixedRotation(true);
    }
}
```