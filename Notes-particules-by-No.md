sur un objet, add Component > Particle System  
(désactiver le mesh renderer si on veut ne pas voir l'objet qui émet les particules)  
(les particules servent aux effets visuels: étincelles d'un fusil, feu de camp, feu des réacteurs d'un vaisseau, fumée, neige qui tombe, bulles, pluie, plankton, lucioles, splortchs de sang, bancs de poissons, mouches, et vols d'oiseaux, un homme-ombre bizarre (désactiver le mesh renderer d'Ethan et le prendre comme émetteur avec une start speed très basse),  etc.)  

un Particle System spawne des particules constament, avec une vélocité donnée  
duration: durée d'un cycle de spawn de particules  
Looping: est-ce que le cycle boucle (si non, à un moment les particules vont arrêter de spawner)  
Prewarm: est-ce qu'on voit le début où les premières particules apparaissent ou est-ce que l'ordi prétend qu'il était déjà en train de spawner des particules avant ça.  
Start Delay: combien de temps après le début de la scène est-ce que les particules commencent à apparaître  
Start Lifetime: au bout de combien de temps une particule disparaît  
Je suppose que le reste est assez bien expliqué dans unity quand on hover la souris au-dessus des options.  
tester les petites flèches à droite des options ("curve" est marrant (double-cliquer à un endroit de la courbe pour ajouter une poignée modifiable))  
On sait avoir un gradient comme start color (la première particule du cycle aura la couleur de gauche, la dernière celle de droite)  

Max Particles: le nombre max de particules qui peuvent être présentes à la fois (histoire de pas faire crasher l'ordi)  
Color over Lifetime: change leur couleur selon leur âge  

SubEmitter: des particules qui peuvent émettre des particules (en mode feu d'artifice)  
Texture Sheet Animation: on peut animer les sprites des particules (genre pour un papillon qui vole)  
Renderer: les particules peuvent être des sprites 2D (Billboard), mais aussi des mesh 3D (on peut en donner plusieurs, et il choisit le mesh de chaque particule au hasard), ou d'autres trucs  
pour changer leur materiau si vous avez des carrés magenta moches, c'est dans l'onglet Renderer du Particle System  

décocher playOnAwake si on veut pouvoir les activer grâce à un script  