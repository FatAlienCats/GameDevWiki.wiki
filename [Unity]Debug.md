# Debugging C# Code

```
Debug.Log($" Assigning instance: {_instance.name} : from resource load");
Debug.LogWarning($" Assigning instance: {_instance.name} : from resource load");
Debug.LogError($" Assigning instance: {_instance.name} : from resource load");

```

Conventions for Clarity:
1. Comment above Debug line to explain why it's useful. 

2. If not needed all the time / not shipped comment it out when not using it.

3. Otherwise delete debug once finished using it.