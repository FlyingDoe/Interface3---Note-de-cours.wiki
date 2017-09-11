On met en transparent, et comme on veut que l'effet passe au dessus des objet transparent, on le met dans la queue transparente, plus 10.
```
Tags { "RenderType"="Transparent" "Queue"="Transparent+10" }
```

On désactive le culling ( à placer juste après `LOD 200`)
```
Cull off
```

On va avoir besoin du vertex shader pour pouvoir accéder au Z buffer.