### Script C# Consume.cs
```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

[ExecuteInEditMode]
public class Consume : MonoBehaviour
{
    private float transition = -0.1f;
    private bool animate = false;

    private Material mat;

    private void Start()
    {
        mat = Instantiate(GetComponent<MeshRenderer>().sharedMaterial);
        GetComponent<MeshRenderer>().material = mat;
    }

    private void Update()
    {
        if (animate)
        {
            transition += 1/80f;
            if (transition >= 1)
            {
                transition = 1f;
                animate = false;
            }

            mat.SetFloat("_Transition", transition);
        }
    }

    public void ConsumeObject()
    {
        Debug.Log("Consume paper");
        transition = -0.1f;
        animate = true;
    }

}
```

### Shader
```
Shader "Custom/burningMat" {
	Properties
	{
		_Color("Color", Color) = (1,1,1,1)
		_MainTex("Albedo (RGB)", 2D) = "white" {}
		_TransitionTex("Transition texture (G)", 2D) = "white" {}
		_Glossiness("Smoothness", Range(0,1)) = 0.5
		_Metallic("Metallic", Range(0,1)) = 0.0
		_Transition("Transition", Range(-0.1, 1.1)) = 0.5
	}
		SubShader
		{
			Tags { "RenderType" = "Opaque" }
			LOD 200
			Cull back

			CGPROGRAM
			#pragma surface surf Standard fullforwardshadows addshadow
			#pragma target 3.0

			sampler2D _MainTex;
			sampler2D _TransitionTex;

			struct Input {
				float2 uv_MainTex;
				float2 uv_TransitionTex;
			};

			half _Glossiness;
			half _Metallic;
			fixed4 _Color;
			float _Transition;

			void surf(Input IN, inout SurfaceOutputStandard o)
			{
				float limit = tex2D(_TransitionTex, IN.uv_TransitionTex).g;

				clip(limit - _Transition); // si valeur <0, il arrete de faire le rendu du pixel

				fixed4 c = tex2D(_MainTex, IN.uv_MainTex) * _Color;
				o.Albedo = c.rgb;
				o.Metallic = _Metallic;
				o.Smoothness = _Glossiness;
				o.Alpha = c.a;

				o.Emission = smoothstep(0.1f, 0.0f, limit - _Transition) * float3(2.0f, 0.2f, 0.0f) ;
			}
			ENDCG

			Cull front

			CGPROGRAM

			#pragma surface surf Standard fullforwardshadows
			#pragma target 3.0

			sampler2D _MainTex;
			sampler2D _TransitionTex;

			struct Input {
				float2 uv_MainTex;
				float2 uv_TransitionTex;
			};

			half _Glossiness;
			half _Metallic;
			fixed4 _Color;
			float _Transition;

			void vert(inout appdata_full v)
			{
				v.normal *= -1.0f;
			}

			void surf(Input IN, inout SurfaceOutputStandard o)
			{
				float limit = tex2D(_TransitionTex, IN.uv_TransitionTex).g;

				clip(limit - _Transition);

				fixed4 c = tex2D(_MainTex, IN.uv_MainTex) * _Color;
				o.Albedo = c.rgb;
				o.Metallic = _Metallic;
				o.Smoothness = _Glossiness;
				o.Alpha = c.a;

				o.Emission = smoothstep(0.1f, 0.0f, limit - _Transition) * float3(2.0f, 0.0f, 0.0f);
			}

			ENDCG
		}
			FallBack "Diffuse"
}

```