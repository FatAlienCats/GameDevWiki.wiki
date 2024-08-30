# Controller Input
Controller Guide Rewired
Rewired Documentation: https://guavaman.com/projects/rewired/docs/Documentation.html
![image](https://github.com/user-attachments/assets/0c7d8b52-a034-4e82-8a39-83dddf84a458)


# Mouse Input
## Converting Mouse to worldspace 
### 2D
```csharp
 public static Vector2 GetMouseToWorld2DPosition()
        {
            Vector3 mousePos = Input.mousePosition;
            mousePos.z = Camera.main.nearClipPlane;
            Vector3 Worldpos = Camera.main.ScreenToWorldPoint(mousePos);
            Vector2 Worldpos2D = new Vector2(Worldpos.x, Worldpos.y);
            return Worldpos2D;
        }
```
### 3D