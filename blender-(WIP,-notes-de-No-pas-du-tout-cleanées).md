blender shortcuts et rigging

dans les user preferences il y a moyen de zoom towards mouse position et rotate around selected object
Shift A: Add object menu
Alt G: remettre pos à 0
Alt R: remettre rot à 0
Alt S: remettre scale à 0

si on genre G et on veut keep to an axis, say, Z: juste un Z est le Z global; deux Z est le Z local
R R: free rotate pas selon la vue
. recentrer la scène

Ctrl A: appliquer les transfos (pour UV mapping et pr unity importing)

C : circle select
ctrl (appuyé): sélection lasso
Rclic ctrl(appuyé): selection continue entre deux points
Rclic alt (appuyé): ring selection
ctrl I: inverser la sélection
ctrl B: ajouter un biseau (molette pour ajouter des cuts)
ctrl +: augmenter la sélection (sélectionner les faces/vertices/edges directement liés)
ctrl -: réduire la sélection


Alt D: deux objets différents qui pointent vers le même maillage; duplicat lié; change l'un ça change l'autre

delete> edge loops: simplifie le mesh en supprimant les edge loop et reliant les vertices orphelins

ctrl tab: passer de vertice à edge à face

ctrl B (obj mode, 3D view): créer une fenêtre de rendered mode
ctrl alt B: l'enlever

/ (pavNum): vue locale: ne voir que l'objet sélectionné (l'invrese de H)

tester G G et R R et G G G et G Z et tout ça

G Z: grab sur Z
G Shift Z: grab sauf sur Z (surtout utile pour les scale)

shift S snap cursor to stuff


brigde edge loop pour faire un trou entre deux faces

UVs:
ctrl A: average size of selected
ctrl P: remettre les UV vertices dans un carré (toujours dépliés pareil, mais bougés pour qu'ils entrent dans la UV tex )
Display>Stretch: show (with colour) how deformed the face is
ligne du bas> Sticky Selection Mode > Disabled : pour pouvoir bouger une face's UVs sans bouger les vertices du voisin

UV window, paint mode: F, ShiftF, ctrlF: change stuff




rigging
altG en pose mode, remettre la pos à 0
altR la rot
altS la scale 


X: dissolve

décocher Deform pour les os qui controllent pex l'ik
bake action -> pour baker les mouvements de la BSpline sur les os
hooks -> pour animer une courbe (ou un mesh)
IK Spline -> utiliser une BSpline pour contraindre les params d'une chaine de bones

quand on met des contraintes, on peut choisir de les appliquer selon l'axe global, local ou pose
on peut utiliser le paramètre "influence" des bone constraints pour les turn on and off en animant leur valeur 
extrapolate -> on va de 0 à 1; on peut aussi aller au-delà.
transformation-> convertir pex une position d'un bone vers pex une rotation d'un autre; pour les os, toujours être en pose space (ni local ni world)

curves window > mode drivers; ajouter un driver dans la fenetre 3D, ajouter une variable dans la fenêtre des curves, et lier.
copy data path (à être utilisé pour les drivers)
lier des custom properties à des drivers pour activer/désactiver l'IK grâce à leur Influence sans avoir à toucher à l'os directement mais juste grâce à son controller bone

utiliser le damped track plutôt que le track to (qui est legacy) pour regarder vers
stretch to fait pareil mais stretche (duh)

constraint childOf: créer un parent (pex si t'en as déjà un? ou si tu veux savoir le désactiver I guess)

F6: avoir le menu d'option des outils en fenêtre flottante
bridge pour faire plein de faces d'un coup
alt clicDroit selectionner tout un edge loop
ctrl alt clicDroit selectionner les edges transversaux d'un edge loop

modifier solidify pour transformer une face en objet avec des faces; genre un rectangle en brique, ou un chemin en serpent

modifier floor: empeche un bone d'aller au-delà de la position d'un autre (selon les options, l'orientation du floor peut suivre la rotation de l'os ou non)

Shift I (cible puis suiveur): make IK

Shift S: menu pour centrer les trucs

Ctrl Tab: switcher avec le mode pose
si deux bones sont parents mutuels directs, il peut y avoir des pbs d'affichage si tu grab ou scale ou rot et Echap. Mettre un bone intermédiaire pour qu'ils ne soient plus parents directs

il est possible de changer la couleur des bones en les mettant dans des groupes et en changeant la couleur des bones du groupe

les blend Shapes sont par défaut dans le meshRenderer de l'objet dans Unity

(Préférences>File> Auto Run Python Scripts)
pour pouvoir passer facilement de IK à FK:
dupliquer la chaine de bones. L'une est IK (pas de deform), l'autre FK (mesh deform). Chaque FK a un modifier Copy Rotation qui prend pour cible son correspondant IK. En changeant l'influence de ce modifier, on passe de FK à IK.
Pour changer facilement l'influence: la lier à une propriété qu'on met sur le IK Goal
mode Pose; (Bone: IK Goal) Add Custom Property
mode Pose; (Bone: le FK dont on s'occupe) clic Droit sur Influence, Add Driver (manually create later)
dans la fenêtre des courbes, en mode driver, mettre dans Expression ce qu'on a trouvé dans Copy Data Path dans le sous-menu de la fenêtre 3D en clic droit sur la propriété
var > single Property; Prop> armature; Path> résultat de Copy Data Path (si ça buggue, changer le nom  de la custom property en "prop")
(dans "Expr", mettre "var")

lier la rotation d'un bone à un shape key (avec les drivers) pour simuler des muscles et contrebalancer les defects de weight painting
et/ou utiliser des modifiers Stretch To
(Stretch To c'est la vie, cf les fichiers d'exemple qu'il nous a donnés)