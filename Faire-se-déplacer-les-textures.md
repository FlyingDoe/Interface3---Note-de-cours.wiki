Pour déplacer une texture en fonction du temps, il faut modifier les uv de la texture. Pour ce faire :

Rajouter les propriétés de vitesse :
```
_HorizontalSpeed("Hozizontal speed", Range(-1, 1)) = 0.2
_VerticalSpeed("Vectical speed", Range(-1, 1)) = 0.2
```

Dans votre calcul de shader (surface ou vertex ou fragment), ajouter la ligne
```
float2 uv = [le nom local des uv de la texture choisie]
            + float2(_Time.y * _HorizontalSpeed, _Time.y * _VerticalSpeed);
```
et remplacer toutes les itération du nom local des uv par la nouvelle valeur calculée. Par exemple, `tex2D(_MainTex, uv_MainTex)` devient `tex2D(_MainTex, uv)`.