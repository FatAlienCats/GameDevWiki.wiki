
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
rigidBody.AddForce(movement, ForceMode.Acceleration);
```
There are several modes for adding for the an object
```csharp
rigidBody.AddForce(force, ForceMode.Impulse);
rigidBody.AddForce(force, ForceMode.Acceleration);
rigidBody.AddForce(force, ForceMode.Force);
rigidBody.AddForce(force, ForceMode.VelocityChange);
```
``
### Jump 2D
```csharp
Vector2 force = new Vector2(0, jumpPower);
rigidBody.AddForce(force, ForceMode.Impulse);
```
# Raycasts
## 2D RayCast

## Ground Check
The following function shoots a ray down from the transform and returns true if it collides with object.
```csharp
public bool GroundCheck()
    {
        RaycastHit hit;
        if (Physics.Raycast(transform.position, Vector3.down, out hit, distToGround + 0.1f))
        {
            _slopeAngle = (Vector3.Angle(hit.normal, transform.forward) - 90);
            //Debug.Log("Grounded on " + hit.transform.name + "\nSlope Angle: " + _slopeAngle.ToString("N0") + "°");
            return true;
        }
        return false;
    }
```
# Triggers
Triggers in Unity need the following to work:
1. Both object with trigger collider and other collder need to have a collider
2. The none trigger object needs to have a rigid body set to kinematic or Dynamic
