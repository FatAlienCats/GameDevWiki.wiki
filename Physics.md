
## Method 1: Direct Input to Velocity
This movement function ignore the physics of the object and directly changes the velocity of the object. I creates a very snappy movement that if using a controller joystick allows for finite movement. I used something similar for Smash Crates but using a Vector2.

**Warning:** at high velocities unity will struggle to calculate collisions and objects might clip through walls.
```csharp
void Movement3D(vector3 direction, float movementSpeed)
{
        rigidBody.velocity = new Vector3(direction.x * movementSpeed, rigidBody.velocity.y, direction.y * movementSpeed);

}
```
## Method 2: Add Force
In this approach you are moving the gameobject by applying force to the physics object. This allows for unitys collision system to calculate even at very high speeds. 
```csharp
Vector3 movement = new Vector3(direction.x*movementSpeed, 0f, direction.y*movementSpeed);
rb.AddForce(movement, ForceMode.Acceleration);
```