On met en transparent, et comme on veut que l'effet passe au dessus des objet transparent, on le met dans la queue transparente, plus 10.
```
Tags { "RenderType"="Transparent" "Queue"="Transparent+10" }
```

On désactive le culling ( à placer juste après `LOD 200`)
```
Cull off
```

On va avoir besoin du vertex shader pour pouvoir accéder au Z buffer.

donc dans le pragme on rajoute `vertex:vert` et `alpha:fade`
```
#pragma surface surf Standard fullforwardshadows vertex:vert alpha:fade
```


prépriété  : pas besoin de `_MainTex`, `_Glossiness`, `_Metallic`. Color en HDR, et on rajoute un Fresnel
```
[HDR]_Color ("Color", Color) = (1,1,1,1)
_FresnelPower("Fresnel Power", Range(0.2, 3)) = 1.0
```

On peut donc retirer `sampler2D _MainTex;`, `half _Glossiness;` et `half _Metallic;`, ainsi `float2 uv_MainTex;` que dans le `struct Input`.


dans `Input` on rajoute la direction de la caméra et la position de l'écran, qui sont des variable standard, ainsi que la distance à la caméra, à calculer plus tard :
```
float3 viewDir;
float4 screenPos;
float eyeDepth;
```


on rajoute un vertex shader
```
void vert(inout appdata_full v, out Input) { }
```

Dans celui ci 
```
UNITY_INITIALIZE_OUTPUT(Input, o); // on lui pass le type de la structure, et la variable où c'est stocké
COMPUTE_EYEDEPTH(o.eyeDepth); // on calcule eyedetph
```


SURFACE
on effat tout et on ramplace
```
float fresnel = 1.0 - abs(dot(o.Normal, normalize(IN.viewDir.xyz)));
fresnel = pow(fresnel, _FresnelPower);
o.Emission = _Color;
o.Alpha = fresnel;
```

Et hop orbe d'effet !

***

Mais pas d'effet de pénétration d'objet.

on rajoute
```
sampler2D_float _CameraDepthTexture;
float4 _CameraDepthTexture_TexelSize;
```
Texel = Texure Element



