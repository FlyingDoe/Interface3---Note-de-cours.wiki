# Effet de distorsion
(réfraction de la lumière)
Utilisé pour : cristaux, heat wave au dessus du feu, etc.

Réflexion et réfraction.
![réflexion réfraction](https://d2gne97vdumgn3.cloudfront.net/api/file/uYgeYVv2QgmN2KEcmJyC)
au plus un objet est rugueux, au plus le rayon réfléchi sera diffus (ex : bois).


au plus l'angle de vue est rasant, au plus il y aura de réflexion. au plus l'angle de vue est proche de la normale (= perpendiculaire), au plus on verra de la réfraction.

Pour calculer le pourcentage de réflexion vs réfraction, nous allons utiliser le fresnel.

![reflexion_refraction.png](../blob/master/Ressources/reflexion_refraction.png?raw=true)

***

Aujourd'hui nous allons faire un shader avec un effet de verre martelé, qui aura une structure dessus.

On part d'un shader de base.