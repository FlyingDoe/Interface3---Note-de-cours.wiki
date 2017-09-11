On met en transparent, et comme on veut que l'effet passe au dessus des objet transparent, on le met dans la queue transparente, plus 10.
```
Tags { "RenderType"="Transparent" "Queue"="Transparent+10" }
```

On désactive le culling ( à placer juste après `LOD 200`)
```
Cull off
```

On va avoir besoin du vertex shader pour pouvoir accéder au Z buffer, ainsi que de savoir gérer la transparence.

donc dans le pragma on rajoute `vertex:vert` et `alpha:fade`
```
#pragma surface surf Standard fullforwardshadows vertex:vert alpha:fade
```

propriétés  : pas besoin de la texture principale `_MainTex`, de la brillance `_Glossiness` ni de l'effet métal `_Metallic`. Nous mettons la couleur en HDR, et on rajoute un Fresnel.
```
[HDR]_Color ("Color", Color) = (1,1,1,1)
_FresnelPower("Fresnel Power", Range(0.2, 3)) = 1.0
```

Nous pouvons donc retirer les variables `sampler2D _MainTex;`, `half _Glossiness;` et `half _Metallic;`, ainsi `float2 uv_MainTex;` dans le `struct Input`.


dans `Input` nous rajoutons la direction de la caméra et la position de l'écran, qui sont des variable standard, ainsi que la distance à la caméra, à calculer plus tard :
```
float3 viewDir;
float4 screenPos;
float eyeDepth;
```

Nous créons un vertex shader :
```
void vert(inout appdata_full v, out Input) { }
```

Dans celui ci, on passe le type de la texture et le nom où elle est stockée, et on calcule la distance à la caméra :
```
UNITY_INITIALIZE_OUTPUT(Input, o);
COMPUTE_EYEDEPTH(o.eyeDepth);
```


Dans le surface shader, nous effaçons tout, et remplaçons par :
```
float fresnel = 1.0 - abs(dot(o.Normal, normalize(IN.viewDir.xyz)));
fresnel = pow(fresnel, _FresnelPower);
o.Emission = _Color;
o.Alpha = fresnel;
```

Et hop orbe d'effet !

***

Mais pas d'effet de pénétration d'objet.

on rajoute dans les variables
```
sampler2D_float _CameraDepthTexture;
float4 _CameraDepthTexture_TexelSize;
```
=> Texel = Texure Element

on rajoute une propriété 
```
_InvertFade("Soft edge factor", Range(0.01, 10)) = 1.0
```

Et dans le surface shader nous rajoutons :

Vient ensuite le vertex shader. Nous allons utiliser plusieurs macros fournies par Unity, afin de se simplifier la vie. Nous allons d'abord obtenir la valeur brute du Z buffer, que nous allons ensuite linéariser pour obtenir une distance. Nous récupérons ensuite la distance de à la caméra, et nous calculons le fade, afin d'avoir une transition progressive pour l'alpha.
```
float rawZ = SAMPLE_DEPTH_TEXTURE_PROJ(_CameraDepthTexture, UNITY_PROJ_COORD(IN.screenPos));
float sceneZ = LinearEyeDepth(rawZ); 
float camDist = IN.eyeDepth;
float fade = 1.0 - saturate((sceneZ - camDist) * _InvertFade); // saturate = clamp entre 0 et 1
```

et nous modifions la valeur de alpha;

```
o.Alpha = max(fresnel, fade); // on combine les deux
```

ET HOP
***
Et si on veut faire un intérieur/ extérieur au valume?

propriété et variables
```
[HDR]_BackColor ("Color", Color) = (1,1,1,1)
```

et on change les émissions en : 
```
o.Emission = lerp(_Color, _BackColor, step(NdotV, 0));
```

mais c'est moche !

Donc, le faire en deux passe.




***

***

***


```
Shader "Custom/Material13" 
{
	Properties 
	{
		[HDR]_Color("Color", Color) = (1,1,1,1)
		[HDR]_BackColor("Back color", Color) = (1,1,1,1)
		_FresnelPower ("Fresnel power", Range(0.2,3)) = 1.0
		_InvertFade("Soft edge factor", Range(0.01, 10)) = 1.0
	}
	SubShader {
		Tags { "RenderType"="Transparent" "Queue"="Transparent+10"}
		LOD 200
		
		Cull front

		CGPROGRAM
		#pragma surface surf Standard fullforwardshadows vertex:vert alpha:fade
		#pragma target 3.0

		struct Input 
		{
			float3 viewDir;
			float4 screenPos;
			float eyeDepth;
		};

		sampler2D_float _CameraDepthTexture;
		float4 _CameraDepthTexture_TexelSize;
		float _InvertFade;
		float _FresnelPower;
		fixed4 _Color;
		fixed4 _BackColor;

		void vert(inout appdata_full v, out Input o)
		{
			UNITY_INITIALIZE_OUTPUT(Input, o);
			COMPUTE_EYEDEPTH(o.eyeDepth);
		}

		void surf (Input IN, inout SurfaceOutputStandard o) 
		{
			float rawZ = SAMPLE_DEPTH_TEXTURE_PROJ(_CameraDepthTexture,
				UNITY_PROJ_COORD(IN.screenPos));
			float sceneZ = LinearEyeDepth(rawZ);
			float camDist = IN.eyeDepth;
			float fade = 1.0 - saturate(_InvertFade*(sceneZ - camDist));

			o.Emission = _BackColor;
			o.Alpha = fade;
		}
		ENDCG

		Cull back

		CGPROGRAM
#pragma surface surf Standard fullforwardshadows vertex:vert alpha:fade
#pragma target 3.0

		struct Input
		{
			float3 viewDir;
			float4 screenPos;
			float eyeDepth;
		};

		sampler2D_float _CameraDepthTexture;
		float4 _CameraDepthTexture_TexelSize;
		float _InvertFade;
		float _FresnelPower;
		fixed4 _Color;
		fixed4 _BackColor;

		void vert(inout appdata_full v, out Input o)
		{
			UNITY_INITIALIZE_OUTPUT(Input, o);
			COMPUTE_EYEDEPTH(o.eyeDepth);
		}

		void surf(Input IN, inout SurfaceOutputStandard o)
		{
			float NdotV = dot(o.Normal, normalize(IN.viewDir.xyz));
			float fresnel = 1.0 - abs(NdotV);
			fresnel = pow(fresnel, _FresnelPower);

			float rawZ = SAMPLE_DEPTH_TEXTURE_PROJ(_CameraDepthTexture,
				UNITY_PROJ_COORD(IN.screenPos));
			float sceneZ = LinearEyeDepth(rawZ);
			float camDist = IN.eyeDepth;
			float fade = 1.0 - saturate(_InvertFade*(sceneZ - camDist));

			o.Emission = _Color;
			o.Alpha = max(fresnel, fade);
		}
		ENDCG

	}
	FallBack "Diffuse"
}

```