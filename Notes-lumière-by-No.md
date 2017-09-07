objets Light (lumière):
type: Directional (seule la rotation de la lampe compte; imite le soleil)
- Point (seule la position compte; imite une ampoule parfaite)
- Spot (position et rotation comptent)
- area (position, rotation, et taille comptent)

* soft shadows: ombres un peu floues, demandent plus de ressources
* hard shadows: ombres nettes, plus économes.
* no shadows: encore plus économe.

cookie: avoir une forme sur notre lumière (genre le bat signal)
(Unity Version 5.6.0f3: window>lighting>Scene>Other Settings>Spot Cookie)
	
	
window>lighting>Scene>environment
la Sun Source est la lumière qui va changer le fond (la skybox) quand elle change

source: gradient: la sky colour est la couleur réfléchie sur ce qui est pas-éclairé par le haut.
- Equator color est la couleur des faces à l'ombre qui pointent vers les côtés
- Ground color est pour celles qui regardent vers le bas.

window>lighting>Scene:
(Unity Version 5.6.0f3: window>lighting>Scene>Other Settings)
Fog (si on met du fog, il n'y aura pas de détails loin de la caméra: utilise moins de ressources)

Si tu as mis ta lampe en Baking: baked (v5.6: Mode: baked) et tes objets éclairés en Static (cocher la case juste à droite du nom de l'objet dans l'inspecteur); ensuite Window>Lighting>Object>Baking: baked ; puis Build (v5.6: Window>Lighting>Object Maps>Generate Lighting), il précalcule le lightmapping: économise des ressources (au lieu de recalculer la lumière à chaque frame, il leur colle une image dessus où il a peint de fausses ombres; mais du coup les ombres ne bougent pas, donc si genre la nuit tombe, et le soleil bouge mais pas les ombres, ça pue)