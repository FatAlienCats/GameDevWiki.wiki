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
## 3.0.9. MPD KeywordEnum.

```
[KeywordEnum(StateOff, State01, etc...)]
_PropertyName ("Display name", Float) = 0
```
EG
```
Properties
{
// declare drawer Toggle
[KeywordEnum(Off, Red, Blue)]
_Options ("Color Options", Float) = 0

SubShader
// declare pragma and conditions
#pragma multi_compile _OPTIONS_OFF _OPTIONS_RED _OPTIONS_BLUE
...
half4 frag (v2f i) : SV_Target
            {
                half4 col = tex2D(_MainTex, i.uv);
                // generate conditions
                #if _OPTIONS_OFF
                    return col;
                #elif _OPTIONS_RED
                    return col * float4(1, 0, 0, 1);
                #elif _OPTIONS_BLUE
                    return col * float4(0, 0, 1, 1);
                #endif
            }
```
##MPD Enum.
```
[Enum(valor, id_00, valor, id_01, etc ... )]
_PropertyName ("Display Name", Float) = 0
```
EG
```
SubShader
{
    // pass the property to the command
    Cull [_Face]
```
##3.1.1. MPD PowerSlider and IntRange.
```
[PowerSlider(3.0)] _PropertyName ("Display name", Range (0.01, 1)) = 0.08
```

```
[IntRange] _PropertyName ("Display name", Range (0, 255)) = 100
```

##3.1.2. MPD Space and Header.
Headers and space can be used to make UI clearer
```
_PropertyName01 ("Display name", Float ) = 0
// add space
[Space(10)]
_PropertyName02 ("Display name", Float ) = 0
```
EG
```
[Space(20)]
[Header(Specular properties)]

```
#3.1.3. ShaderLab SubShader.
SubShader is where alot of the calculations are performed.
A shader can have multiple SubShaders to allow for different hardware capabilities
##3.1.4. SubShader Tags.
```
Tags
{
    "TagName1"="TagValue1"
    "TagName2"="TagValue2"
}
```
# Replacing Shaders
You can replace shaders at run time with other shaders provided thay have the same RenderType
```
GetComponent<Camera>().SetReplacementShader(
            m_replacementShader, "RenderType");
```
