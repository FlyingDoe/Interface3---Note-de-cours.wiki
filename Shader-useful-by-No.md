shaders-02

Edit>Project Settings > Graphics //changer le mode de rendu  
        - Rendering Path: Forward ou Deferred (le plus léger c'est quand même de baker en forward)  
        - (ne pas mettre de shadows à tout le monde, que si besoin. Et shadows on point light are way heavier than on directional lights)  
        - HDR Mode: FP16 c'est bien. (si on utilise le HDR, sur la caméra cocher "allow hdr"; si on utilise le deferred, sur la camera "allow MSAA" est inutile, parce qu'il ne sait pas le faire)  
Edit>Project Settings>Graphics // changer les settings de qualité. On peut même supprimer certaines qualités  

https://github.com/Unity-Technologies/PostProcessing // plein d'examples de shaders (sur le commun, dans "Ressources")  
après avoir importé ça: Add "PostProcessing Behavious" Component to camera, et dans notre arborescence (genre dans Materials) créer un PostProcessingProfile  
PostProcessinProfile:   
	    - AntiAliasing: what it says on the can (but in post-processing)  
	    - Bloom: glow de l'emit (c'est juste magnifique)  
	    - Color Grading: changer les couleurs  
	    - AO: par rapport à l'AO baked; lui est dynamique; mais doit être recalculé à chaque fois  
	    - Screen Space Reflection: effet miroir en fonction du smoothness des materiaux  
	    - DoF: un peu coûteux. Le réserver pour petite échelle (jeux insectes).  
	    - Motion Blur: coûteux aussi  
	    - Eye Adaptation: attention, speed up et speed down pas trop basses, pas trop longues.  
	    - Aberration Chormatique: sur le bord de l'écran, les blancs se distordent en rouge vert bleu  
	    - Grain: l'abus de grain est mauvais pour la santé.  
	    - Vignette: pas cher. Contours sombres. ou texture crade et noir sombre. Ou texture et watermark au milieu de l'écran. (cool pour quand tu te fais taper pex)  
	
	
btw le langage des shaders s'appelle hsls  

Qd on change params d'un mat, change sur toutes les instances de ce mat; donc pour chaque obj instancié il faut explicitement (on start) instancier une nouvelle copie du matériau (avec un nom différent probs)
On sait changer une couleur rgb en hsv pour la modifier plus facilement mais ça prend du calcul à l'ordi.  

https://docs.unity3d.com/Manual/SL-SurfaceShaders.html  
[ExecuteInEditMode] // jouer le script même quand on n'est pas en mode Play (utile pour tester les trucs)  

catlikecoding.com/unity/tutorials/  
alanzucconi.com/tutorials/  
	//bons tutos unity  
	
	
	pour mettre du fog, l'activer both dans les paramètres de Lighting et dans le profil de postprocess sur la camera  
	https://github.com/SlightlyMad/VolumetricLights //effets de lumière volumétrique (visible: brouillard, rayons de soleil, lampe de poche...) (U probs should take a look at the code too)  
	
	éviter de mettre des choix aux shaders (des if, while, stuff). ça peut ralentir à mort.  
	Le dynamic branching c'est le mal, (par pixel)  
	le static branching c'est ok. (par tex)  
	
	#pragma multi_compile // pour avoir plusieurs versions de la texture (genre pour les différentes versions des graphismes: rapide, bon, meilleur)  
	