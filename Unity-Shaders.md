# Shader Properties
## Declare them for ShaderLab:
```
Properties
    {
        //Syntax for properties -> PropertyName ("display name", type) = defaultValue.
        // do not put a ; at the end of the line or the GPU wont be able to read it
        //variables must be declared here for ShaderLab to display them but also see CGPROGRAM
        _MainTex ("Texture", 2D) = "white" {}
        _Specular ("Specular", Range(0.0, 1.1)) = 0.3
        _Factor ("Color Factor", Float) = 0.3
        _Cid ("Color id", Int) = 2

        _Color ("Tint", Color) = (1, 1, 1, 1)
        _VPos ("Vertex Position", Vector) = (0, 0, 0, 1)

        _Reflection ("Reflection", Cube) = "black" {}
        _3DTexture ("3D Texture", 3D) = "white" {}
        //Toggle
        _Color ("Color", Color) = (1, 1, 1, 1)
         declare drawer Toggle
        [Toggle] _Enable ("Enable ?", Float) = 0
    }

```
## Add a connection in CGPROGRAM
This allows them to be used in the shader code
```
Pass
{
     CGPROGRAM
     // add connection variables here make variables available in CG/Hsls
     sampler2D _MainTex;
     float4 _MainTex_ST;
     float4 _Color;
}
```

## Toggles
`[Toggle] _PropertyName ("Display Name", Float) = 0`

Called in a function like so...
`[Toggle] _Enable ("Enable ?", Float) = 0`
```
half4 frag (v2f i) : SV_Target
            {
                half4 col = tex2D(_MainTex, i.uv);
                // generate condition
                #if _ENABLE_ON
                    return col;
                #else
                    return col * _Color;
                #endif
            }

```