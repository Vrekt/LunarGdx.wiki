Lunar uses (Ashley)(https://github.com/libgdx/ashley) as an ECS. All entities within Lunar are prefixed with `Lunar`

#### Components
There are default entity components within Lunar.

##### **EntityConfigurationComponent**
Stores information about with, height and scaling of the entity.

##### **EntityTextureComponent**
Stores textures and texture regions by name in a `HashMap`.

##### **EntityInstanceComponent**
Stores the current `LunarWorld` the player is in.

##### **EntityPositionComponent**
Stores player position.

##### **EntityVelocityComponent**
Stores player velocity.

##### **EntityPropertiesComponent**
Stores player ID, name, speed, health, and if they are moving.

You can access any of these by using `GlobalEntityMapper`

#### Entities

##### **LunarEntity**
`LunarEntity` will store the Ashley entity instance, a box2d body, rotation and move speed values.

Within `LunarEntity` you can access every component with methods. It is a basic entity with no other logic.

##### **LunarTextureEntity**
Utilizies the `EntityTextureComponent` and has methods to access that.

##### **LunarAnimatedEntity**
Stores current animation states.

##### **LunarEntityPlayer**
The base of local and MP players.

`LunarEntityPlayer` contains logic for input handling, box2d body config, network connection, network config and methods which allow you spawn the player within a world.

##### **LunarNetworkEntityPlayer**
The base of MP player.

`LunarNetworkEntityPlayer` contains network, de-sync, interpolation, movement and velocity logic. This class already handles position, velocity, and forces by it-self.

##### **LunarPlayer**
The basic implementation of `LunarEntityPlayer`. Contains velocity and input logic.

You can use this as a base for your local player entities.

##### **LunarPlayerMP**
The basic implementation of `LunarNetworkEntityPlayer`.



