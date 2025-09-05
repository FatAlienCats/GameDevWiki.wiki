# Logic to use in C#

## Switch Statements
```
public void ChangeSelectionMode(SelectionModes selectionMode)
    {
		expandItemButtonGO.SetActive(false);
		collapseItemButtonGO.SetActive(true);

        switch (selectionMode)
        {
            case SelectionModes.item:

                inputManager.MovableMask = itemLayer;
                break;

            case SelectionModes.furniture:
                //prevent items from being selected
                //make furniture selectable.
                inputManager.MovableMask = furnitureLayer;
                //Might need to change all furniture items to be on item layer?
                break;

            case SelectionModes.background:
                inputManager.MovableMask = backgroundLayer;
                break;

            default:
                break;
        }

    }


```

## Short Cut if statement
Allows for short hand if statements between two values. 
```
Vector3 ws = boolean ? 1: 0;
//ValueToSet = boolCheck ? trueValue : falseValue;
```