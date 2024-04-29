To avoid null Exception errors you can use this bit of code to only run the function if the script exisits on the object provided.
```
if (objectBehindMouse.TryGetComponent(out RoomComponentBase roomComponentBase))
        {
            roomComponentBase.AddObjectToContainer(gameObject);
        }
```