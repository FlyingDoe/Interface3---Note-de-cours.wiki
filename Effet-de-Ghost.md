Créer un **Unlit Shader**.

Ajouter des tags de transparence :
```
Tags { "RenderType"="Transparent" "Queue"="Transparent" }
```

Retirer toutes les lignes de codes contenant le mot "fog", car le shader sera self-émissif.
Optionnel : Ajouter une couleur semi transparente, et multiplier l’albédo par celle-ci.

Dans la passe, définir le blend en alpha, et désactiver l'écriture dans le Z buffer
```
Blend SrcAlpha OneMinusSrcAlpha
ZWrite Off
```
=> il fait un lerp entre backgroud et forground en fonction de l'alpha.

Dans `struct appdata` ajouter : 
```
float4 normal : NORMAL;
```

Dans `struct v2f` ajouter : 
```
float4 color : COLOR0;
```

Faire un dot product entre la normale et la dir de la cam :

dans `v2f vert(appdata v)`
Transformer la direction locale de la normale en direction globale, calculer sa position dans le monde, et le vecteur normalisé entre le point du pixel et la caméra. Ensuite, multiplier la couleur par le produit scalaire de ces valeurs (on max avec 0 pour éviter les couleurs négatives)
```
float3 wNormal = mul(unity_ObjectToWorld, float4(v.normal.xyz, 0)).xyz;
float3 wPos = mul(unity_ObjectToWorld, v.vertex).xyz;
float3 wView = normalize(_WorldSpaceCameraPos - wPos);
o.color = _Color * float4(1,1,1, max(0.0, dot(wNormal, wView)));
```

Dans `fixed4 frag (v2f i)` multiplier `col` par `i.color` :
```
fixed4 col = tex2D(_MainTex, i.uv) * i.color;
```

***

Maintenant ça fonctionne, mais pour l'instant, l'interpolation est linéaire. Pour que cela soit plus joli, un autre type d'interpolation serait plus adapté. Nous allons donc utiliser la fonction power `pow` avec un exposant allant de 0 à +∞ (= montée extrêmement soudaine) (1 = linéaire).

Nous rajoutons donc le float `_Ramp` dans les propriétés :
```
_Ramp ("Ramp", Range(0, 10)) = 1
```

Nous calculons ensuite `transparency` et modifions `o.color` dans `v2f vert(appdata v)`
```
float transparency = max(0, dot(wNormal, wView));
o.color = _Color * float4(1,1,1, pow(transparency, _Ramp));
```

***
Ok, c'est déjà plus joli ! Et si on veut juste l'effet inverse, mais sans refaire tout un Shader ?

On ajoute en propriété `_Style` qui sera une énumération de mots-clef :
```
[KeywordEnum(Normal, Inverted)] _Style("Style", Float) = 0
```

on ajoute un `#pragma` pour indiquer l'importance des mots-clef :
```
#pragma multi_compile _STYLE_NORMAL _STYLE_INVERTED
```

Enfin dans `v2f vert(appdata v)` on inverse la transparence dans le cas où le mot clef Inverted est sélectionné :
```
#if _STYLE_INVERTED
transparency = 1.0f - transparency;
#endif
```
Et paf !

***

Ajoutons maintenant un effet d'hologramme, dépendant de la position dans le monde et le temps.

On ajoute la propriété `_CycleSpeed`
```
_CycleSpeed ("Speed", Range(0, 20)) = 3
```

Ensuite, dans `v2f vert(appdata v)`, nous ajoutons une modulation, que nous appliquons sur `transparency ` :
```
float modulation = sin((wPos.y + _Time.y) * _CycleSpeed);
transparency *= abs(modulation);
```

Mais, cela manque de précision, car c'est calculé par vertex, et pas par pixel. Nous allons donc tout envoyer vers le fragment shader.

Mais pour faire tous ces calculs, nous avons besoin de 3 choses, à transférer du Vertex shader vers le fragment shader.

dans `struct v2f`
enlever
```
float4 color : COLOR0;
```
et ajouter
```
float3 wPos : TEXCOORD1;
float3 wNormal : TEXCOORD2;
float3 wView : TEXCOORD3;
```

dans `v2f vert(appdata v)`
ajouter
```
o.wPos = wPos;
o.wNormal = wNormal;
o.wView = wView;
```

ensuite, transférer le calcul de modiulation et transparence de `v2f vert(appdata v)` vers `fixed4 frag (v2f i)`.

dans `fixed4 frag (v2f i)` remplacer
`wPos` par `i.wPos`, `wNormal` par `i.wNormal`, `wView` par `i.wView`, et dans le calcul de la transparence, y normaliser ces vecteur :
```
float transparency = max(0, dot(normalize(i.wNormal), normalize(i.wView)));
```

`o.color` et `i.color` deviennent `float4 color` :
```
float4 color = _Color * float4(1,1,1, pow(transparency, _Ramp));
```

Il est possible de modifier l'effet en plaçant la `modulation` de la transparence avant ou après l’inversion.

VOILA. **FINI**.