# Morceau de théorie
Effet de distorsion
(réfraction de la lumière)
Utilisé pour : cristaux, heat wave au dessus du feu, etc.

Réflexion et réfraction.

![réflexion réfraction](https://d2gne97vdumgn3.cloudfront.net/api/file/uYgeYVv2QgmN2KEcmJyC)

au plus un objet est rugueux, au plus le rayon réfléchi sera diffus (ex : bois).


au plus l'angle de vue est rasant, au plus il y aura de réflexion. au plus l'angle de vue est proche de la normale (= perpendiculaire), au plus on verra de la réfraction.

Pour calculer le pourcentage de réflexion vs réfraction, nous allons utiliser le fresnel.

![reflexion_refraction.png](../blob/master/Ressources/reflexion_refraction.png?raw=true)

***

Belle eau : utiliser des rouleaux de Gersner et des sinusoïdes. (allez voir le pdf du cours c'est bien fait sérieux)

***
# Shaders

## Verre martelé

Aujourd'hui nous allons faire un shader avec un effet de verre martelé, qui aura une structure dessus.

On part d'un surface shader.

Premièrement, nous allons modifier les *propriétés* en fonction de nos besoins :
- on enlève la texture principale
- on ajoute une normal map
- on ajoute un float d'ntensité de la normale, allant de 0 à 2
- on ajoute une puissance pour notre futur fresnel dans un range de 0.1 à 10 (car une puissance 0 c'est égal à 1)
- on ajoute une intensité de réfraction allant de 0 à 2
- on ajoute in IOR, ou indice de réfraction

Nous obtenons alors :
```
_Color ("Color", Color) = (1,1,1,1)
_BumpMap ("Normal map (RGB)", 2D) = "bump" {}
_BumpIntensity ("Normal intensity", Range(0,2)) = 1
_FresnelPower ("Fresnel power", Range(0.1, 10)) = 1
_RefractionIntensity ("Refraction intensity", Range(0,2)) = 1
_Glossiness ("Smoothness", Range(0,1)) = 0.5
_Metallic ("Metallic", Range(0,1)) = 0.0
_IOR ("IOR", Range(0.5,3)) = 0.9
```
Et nous modifions les variables correspondantes.


On met le rendu en transparent en modifiant les tags.
```
Tags { "RenderType"="Transparent" "Queue"="Transparent"}
```

On déclare la grab pass juste avant CGPROGRAM. entre les accolades, on peut mettre ente guillemets le nom de la passe si on souhaite qu'elle soit nommée (voir avantage d'une passe nommée)
```
GrabPass
{}
```

On déclare les **variables**
```
sampler2D _GrabTexture;
float4 _GrabTexture_TexelSize;
```

On va avoir besoin d'un vertex shader, donc un l'ajoute dans les pragma, et on passe en target 5.0.

Dans le `Input` on remplace la texture par la normal map. On y ajoute `worldWormal`, la direction de vue, la position de l'écran (car on accede la une copie du Zbuffer) et ??Wview .
```
float2 uv_BumpMap;
float3 worldWormal; INTERNAL_DATA
float3 viewDir;
float4 screenPos;
float3 Wview;
```

On écrit le **vertex shader**, où `appdata_full` l'ensemble des informations au niveau du vertex buffer.
```
void vert(inout appdata_full v, out Input o) {} 
```

on y fait le unity initialize output,
UNITY_INITIALIZE_OUTPUT(Input, o); //macro unity pour qu'il remplisse déjà tout ce qu'il peut, cad calculer screenPos, etc.

ensuite on calcule le Wview nous même, donc on doit calculer `worldPos`, la position en coordonnées globales. Pour ce faire, on multiplie la position en coordonnées locales par `unity_ObjectToWorld`, la matrice permettant de passer des coordonnées locales aux coordonnées globales.

enfin, o.Wview est obtenu en normalisant `_WorldSpaceCameraPos - worldPos`, `_WorldSpaceCameraPos` étant la position de la camera active actuelle.

```
UNITY_INITIALIZE_OUTPUT(Input, o);
float3 worldPos = mul(unity_ObjectToWorld, v.vertex).xyz; 
o.Wview = normalize(_WorldSpaceCameraPos - worldPos);
```


Et maintenant, on attaque le **surface shader** !

première étape, récupérer la normal map, en la scalant avec le `_BumpIntensity`. Ensuite on calcule le décalage en fonction de la normal map, en interpolant entre l'effet à font (= notmal map) et pas d'effet du tout (0), multipliée par `_GrabTexture_TexelSize.zw` fois un facteur (ici hardcodé à 0.01). Puis, nous calculons les uv réelles, en utilisant la position à l'écran et le décalage que nous venons de calculer. La couleur de background sera la texure grabée, avec les uv calculées. L'albedo est éégale à la couleur. On met l'alpha à 1. On rajoute une émission égale à la couleur de background.

```
float3 nrm = UnpackScaleNormal(tex2D(_BumpMap, IN.uv_BumpMap), _BumpIntensity);
float2 offset = lerp(nrm.xy, 0.0.xx, _IOR) * _GrabTexture_TexelSize.zw * 0.001 ;
float2 uv = (IN.screenPos.xy / IN.screenPos.w) + offset;
float backgroundColor = tex2D(_GrabTexture, uv);

o.Albedo = _Color;
o.Metallic = _Metallic;
o.Smoothness = _Glossiness;
o.Alpha = 1;
o.Emission = backgroundColor;
```

Et paf !

***

Maintenant ça fonctionne, mais quand on met change la couleur de l'objet dans l'éditeur, on voit encore les autres couleur. Pour bien filtrer les couleurs, on va madifier les émission.

```
o.Emission = backgroundColor * _Color;
```

On peut aussi voir que les réfraction ne sont pas vraiment correcte. On va donc calculer le fresnel, juste après avoir importé la normale map.

```
float fresnel = saturate(1 - dot(normalize(IN.viewDir.xyz), nrm));
fresnel = pow(fresnel, _FresnelPower);
```
Ce fresnel va servir à modifier l'intensité de la couleur émise, et à la couleur de l'objet, afin d'avoir de la réflexion sur les bord de l'objet, et de la réfraction vers son centre.
```
o.Albedo = _Color * fresnel;
o.Emission = backgroundColor * _Color * (1 - fresnel);
```

et on va mettre plus tard dans la queue, à ajuster en fonction des autres shaders (on avait mis la bulle d'effet à +10)

```
Tags { "RenderType"="Transparent" "Queue"="Transparent+20"}
```

***

Et si on peut nommer notre grab pass ?
```
GrabPass
{
	"_GrabTexture2"
}
```

remplacer `_GrabTexture` par `_GrabTexture2` partout.

et si on fait un shader supplémentaire qui utilise le même nom pour leur grabpass utiliseront la même, ce qui permettra de gagner beaucoup en performances.

***

et si on veut des zones plus opaques que les autres? il suffit de mettre une texture sur le fresnel.

## Eau

