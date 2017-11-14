`Debug.Log()` // quand on lance le jeu les messages sont ignorés (je crois que ça prend quand même de la mémoire?  
`print()` // quand on lance le jeu en commandline, il met les print() ici; donc faire attention à ce qu'on y met.

`Invoke("script", float)` // utiliser script après float secondes  
`InvokeRepeating("script", start, intervalle)` // utiliser script après start secondes toutes les intervalle secondes

quand on crée un objet, le mettre dans une liste statique; pour détruire tous les objets de ce type il suffit de parcourir la liste, au lieu d'utiliser Find qui est super lent

design pattern: on a des problèmes qui reviennent tout le temps: se créer une biliothèque de leurs solutions  
object pool: plutôt que de créer des objets et les détruire quand tu n'en as plus besoin, se créer une liste avec les objets, juste inutilisés pour l'instant. Quand on en a besoin, on va les chercher là.

```
[Range(0,float.MaxValue)] // la valeur est toujours positive  
[SerializeField] // la ligne suivante est visible (et modifiable?) dans le GUI 
    //mais privée quand même pour les autres scripts  
private float truc;  
```

```
OnValidate() //quand on tape Enter dans le GUI, 
    // genre quand on a défini une valeur, il DoStuff 
    //- genre pour le remettre à 0 s'il était plus petit  
{  
DoStuff();  
}  
```


`Reset()` //appelé dès qu'on crée le script ou le remet à zéro  

```
[System.Serializable] // la ligne suivante sera 
    // dans son propre petit menu défilant tout propre dans le GUI  
public class Range{  
    public float axeX;  
    public float axeY;  
    public float axeZ;  
}  
```

`public enum Truc {"Test", "Essai", "Va chier"};` //maintenant le designer 
    //il choisit Truc dans un menu déroulant (choix limités)  

```
[Header("Paramètres")] // mettre un titre 
    // au milieu des listes de paramètres dans le GUI  
[Tooltip("This variable does that")] //pour avoir une définition 
    //quand ton designer hover sur le nom de la variable  
[HelpURL("")] //une adresse personnalisée pour le manuel de ta fonction perso  
```

// check the ObjectBuilderEditor  
`GUILayout.Button` // créer un bouton dans le GUI d'un script  

parfois on a un message d'erreur parce qu'on n'a pas mis le script dans le fichier Editor (ceux utilisant UnityEditor)  

//il y a des objets/propriétés de type TextArea. Pour avoir plusieurs lignes personnalisables dans le GUI du script  

```
[MenuItem("Test/Truc/Chose _%&c")] // crée un bouton dans le menu de unity 
    // (à côté de File, Edit, etc.), 
    //qui exécute DoStuff(); si ctrlAltC n'est pas déjà utilisé ailleurs, 
    // alors ça devient le raccourci pour cette fonction  
public static void DoStuff(){  
DoingSomeStuff();  
}  
```


exo:  
un joueur a   
    une vie de 0 à 100 (pendant le jeu, si tombe à 0, détruire l'objet)  
    un nom (si vide, aléatoire)  
    un sexe (enum)  
    un bouton "nom aléatoire"  
dans le menu principal:  
    raccourci pour créer un perso (objet vide avec un script de vie)  


***


repositionner la caméra facilement:    
on se positionne comme il faut; sélectionne la caméra, GameObject > Align with view  

réflexion: rappel: créer une réflexion probe ou ça ne marche pas  

NavMesh: rappel:    
    - pour générer le NavMesh, Window>Navigation (onglet Bake, bouton Bake une fois qu'on a tout paramétré; il faut que tout le sol et les obstacles soient sélectionnés)  
    - Mettre les objets dont est composé le navmesh en static.  
        - soit en haut à droite dans l'inspecteur de l'objet  
        - soit dans l'onglet Navigation > Object > Navigation Static  
    - mettre un NavMeshAgent au perso contraint par le navmesh.  
    - pour utiliser un NavMeshAgent dans un script, on a besoin de "using UnityEngine.AI" (possiblement que dans la version la plus récente de unity)  
    - NavMeshAgent.SetDestination(targetObject.transform.position);  

	
exos faits aujourd'hui:  
    - faire une boule réfléchissante  
    - faire un plan qui sert de mirroir sans utiliser de réflexion (il faut utiliser une RenderTexture et une deuxième caméra)  
    - faire une balle qui patrouille entre différents points (choisis aléatoirement parmi une liste).  



------------------

autres trucs random utiles:
on sait utiliser le navMesh pour contraindre les mouvements de notre player, peu importe la manière dont on le fait se déplacer (nécessite un NavMeshAgent)