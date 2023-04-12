# Naming conventions
```csharp
Public Variables -> Captials eg -> public var AnotherVariable;

Private Variables -> _camelCase -> eg private var _anotherVariable;

Local Variable -> camelCase -> eg: var anotherVariable=0;
```

# Events
```csharp
// Need to be referencing unitys event system at top
using UnityEngine.Events;

// Standard Unity Events
public UnityEvent jumpEvent; // Allows you to call a function but not pass any dynamic data

// Adding a new custom event system requires you to create a new custom class, this can be done in a script or as a separate class.
[System.Serializable] // stores the class below as a assesable class
public class Vector2Event:  UnityEvent<Vector2> {}  // Creates custom class
public Vector2Event MovementEvent;  // Creates new variable of custom class
```
# Range Slider
```csharp
[Range(1.0f, 100.0f)]  // makes the variable below it a range slider.
public float movementSpeed;
```
# Enum
```csharp
enum forceMode { force, acceleration, impulse, velocityChange };
[SerializeField]
forceMode _forceMode;
```
# Headers
```csharp
[Header("Title")]
// variables under header
```
# Tooltips
```csharp
[Tooltip("Health value between 0 and 100.")]
int health = 0;
```