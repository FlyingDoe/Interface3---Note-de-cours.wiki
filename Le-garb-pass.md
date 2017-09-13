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

Aujourd'hui nous allons faire un shader avec un effet de verre martelé, qui aura une structure dessus.

On part d'un surface shader.

Propriété:
- on enlève main tex
- on ajoute une normal map.
- on ajoute un float  normal intensity, allant de 0 à 2
- on ajoute une puissance du fresnel dans un range de 0.1 à 10, car une puissance 0 c'est égal à 1
- on ajoute une intensité de réfraction allant de 0 à 2
- on ajoute in IOR, ou indice de réfraction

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
Et on ajoute les variables correspondantes.

On met le rendu en transparent en modifiant les tags.
```
Tags { "RenderType"="Transparent" "Queue"="Transparent"}
```

On déclare la grab pass juste avant CGPROGRAM (nommé ou pas)
```
GrabPass
{}
```
On déclare les variables
```
sampler2D _GrabTexture;
float4 _GrabTexture_TexelSize;
```

On va avoir besoin d'un vertex shader, donc un l'ajoute dans les pragma

Dans le `Input` on remplace la texture par la normal map. On y ajoute `worldWormal`, la direction de vue, la position de l'écran (car on accede la une copie du Zbuffer) et ??Wview .
```
float2 uv_BumpMap;
float3 worldWormal; INTERNAL_DATA
float viewDir;
float3 screenPos;
```

On écrit le vertex shader
```
void vert(inout appdata_full, out Input o) // appdata_full c'est toutes les info au niveau du vertex buffer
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


Et maintenant, on attaque le surface shader !

première étape, récupérer la normal map, en la scalant avec le `_BumpIntensity`.
```
float3 nrm = UnpackScaleNormal(tex2D(_BumpMap, IN.uv_BumpMap), _BumpIntensity);
```