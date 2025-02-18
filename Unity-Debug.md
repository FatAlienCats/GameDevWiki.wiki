# Debugging C# Code

```
Debug.Log($" Assigning instance: {_instance.name} : from resource load"); // Used for general feedback and testing.
Debug.LogWarning($" Assigning instance: {_instance.name} : from resource load"); // For use if something is wrong but game can still run.
Debug.LogError($" Assigning instance: {_instance.name} : from resource load"); // For use if something is wrong and need to stop the game building.

```

Conventions for Clarity:
1. Comment above Debug line to explain why it's useful. 

2. If not needed all the time / not shipped comment it out when not using it.

3. Otherwise delete debug once finished using it.


# Gizmos and Handles
[Gizmos and Handles Unity Doc](https://docs.unity3d.com/6000.0/Documentation/Manual/gizmos-and-handles.html)
To add shapes and lines to the scene add Gizmos into
```OnDrawGizmos()```



# Handles
To add text to scene for debug use handles
```
Handles.Label(points[0], "Text");
```