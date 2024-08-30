# Naming conventions
```csharp
Public Variables -> Captials eg -> public var AnotherVariable;

Private Variables -> _camelCase -> eg private var _anotherVariable;

Local Variable -> camelCase -> eg: var anotherVariable=0;
```
# Variable Types
## Custom Events
Events aren't variables but like variables they are created at the top of the class. They allow you to invoke functions from other gameObjects at particular times during your script. Unlike referencing in an object directly, events allow you to have multiple different calls happen on the same invoke call.
```csharp
// Need to be referencing unitys event system at top
using UnityEngine.Events;

// Standard Unity Events
public UnityEvent jumpEvent; // Allows you to call a function but not pass any dynamic data

// Adding a new custom event system requires you to create a new custom class,
// this can be done in a script or as a separate class.
[System.Serializable] // stores the class below as a assesable class
public class Vector2Event:  UnityEvent<Vector2> {}  // Creates custom class
public Vector2Event MovementEvent;  // Creates new variable of custom class
```
invoke a method by its name
```
Invoke(nameof(MyMethod),0)
```

## Enum
```csharp
enum forceMode { force, acceleration, impulse, velocityChange };
[SerializeField]
forceMode _forceMode;
```
## Custom Variables
In unity you can create custom classes that allow you to store more complex data sets. In the example below we have made a custom class to handle the data for each audio clip used in the game.
```csharp
[System.Serializable]
public class Sound
{
    public string name;
    public AudioMixerGroup mixerGroup;
    public AudioClip clip;
    [Range(0f, 1f)]
    public float volume;
    [Range(.1f, 3f)]
    public float pitch = 1f;
    public bool loop;
    public bool theme = false;
    public float transitionTime = 1f;

    [HideInInspector]
    public AudioSource source;

}
```

# Unity Editor Variable Organisation
## Headers
```csharp
[Header("Title")]
// variables under header
```
## Range Slider
```csharp
[Range(1.0f, 100.0f)]  // makes the variable below it a range slider.
public float movementSpeed;
```
## Tooltips
```csharp
[Tooltip("Health value between 0 and 100.")]
int health = 0;
```
## Hide in inspector
Useful if you need a variable to be accessable to other classes but don't want it visible in inspector.
```csharp
[HideInInspector]
public AudioSource source;
```
## Serialize Field
Shows a hidden variable in the inspector.
```csharp
[SerializeField]
private GameObject _mouseCursor;
```


Generic Variable | camelCase |  
Generic Functions() | PascalCase() |  
Constant Variables | ALL_CAPS |  
boolean Variables | bIsQuestion | Add the prefix of b to boolean variables, naming on booleans should ask questions.
Boolean Functions | HasHitBuildLimit() | Use standard PascalCase for bool function avoiding prefix, but still ask a question.
Callback Functions / Delegates | OnNounVerb() | Use the prefix On. Try to explain when/what it will be used for.
Manager Classes | ClassNameManager | End with the Manager Prefix.
Primary GameObject / Monobehaviour Classes | ClassNameActor | Taking a page from Unreal Engine. If the Class is going to be the primary script on a gameObject and it’s not a Manager. Use the Actor Prefix at the end.
Data Classes | ClassNameData / ClassNameDatabase | These classes should not extend Monobehavior, should purely be a data class or perhaps ScriptableObject in the case of databases
Interfaces | IClassInterface | Another Example: IInteractiveInterface
UI | ClassNameUI | A class that builds and/or updates UI Visuals

 if(condition) Function(withextremelylongparameterclausehere, andAnotheronehere); //Wrong
 vs 
 if(condition)
   Function(withextremelylongparameterclausehere,andAnotheronehere); //Right!
</pre><!--EndFragment-->
</body>
</html>
