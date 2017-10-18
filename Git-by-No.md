git commit -m "Texte commentaire" # préparer un paquet à uploader (y compris des suppressions de fichiers)
git push # upload changes

git add -A # add and commit all changed and new files

dans git bash:


bit bucket > overview > choper l'adresse https du dossier (ou ssh)

cd c:
mkdir repositories 
cd repositories
git clone httpsblablabla # créer un dossier git sur ton ordi, lié à httpsblablabla

git status # alors git ça en est où?
git add -A (--All)  # add and commit all changed and new files
git add blablabla.txt
git add *.txt
git add folder/
git status (again) # alors git ça en est où -maintenant- ?

git commit -m "blabalbla" (--message) // préparer des changements (ajout/suppression de fichiers) à uploader
// so tu as oublié de -m il va dans Vim, et il faut faire :q (ou :wq) pour quitter (ou Inser pour entrer le mode Edit, et Escape pour en partir)


git push # upload changes


git branch nomDeLaBranche # créer une branche
git checkout nomDeLaBranche # se balader et aller sur une autre branche
git branch # montre la hiérarchie
git checkout -b nomDeLaBranche # créer et va dans la branche (got checkout branch bidule)

git branch -d nomBranch # supprimer la branche nomBranch

dir # liste des objets dans le dossier

// switche de branche avant de push, pas forcément avant de commit?
// commiter avant de changer de branche, sinon parfois il râle que les changements vont être perdus
// quand tu switches de branche il change les fichiers sur ton ordi pour mirrorer l'état des branches

git merge nomBranche # fusionne la branche donnée dans celle dans laquelle tu te trouves

git ignore fileName # ne pas le mettre dans les git status suivants je crois 

// qd conflit: ouvrir le fichier dont il dit qu'il pose problème; le modifier (il met côte à côte les deux versions, tu crée une version finale à partir de ça); add; commit.

git-flow: (manière de travailler qui marche bien avec git)
créer des branches:
master : version finie, stable, qui marche. Nouv version du jeu; merge de release
develop : branche principale où on développe; on y met du code qui tourne; merge vers master et vers feature, de hotfixes, release et feature
feature/* : branches de travail; une par fonctionalité à implémenter (de temps en temps, si une feature met trop longtemps à coder, on merge develop dans la feature pour ne pas être en retard sur le main code); merge vers develop et de develop
release/* : branche temporaire; qd release (un gros export, blinde de tests, on les fix, et qd ça marche on le passe à master) ; merge vers master et vers develop, de develop
hotfix/* : tmp: gros bug ds master; merge vers master et vers develop, de master

git flow init # on prévient l'ordi qu'on va utiliser git flow
git flow feature start nomFeature # pour commencer une nouvelle feature (git checkout -b feature/nomFeature)
git flow feature finish # pour clôturer une feature (git checkout master; git merge nomFeature; supprimer la branche feature)
git flow release start nomRelease # commencer une release ( git checkout -b release/nomRelease)
git flow release finish # termine la release et la merge dans master

gitk : gui de l'historique du projet git

si git push ne marche pas:
git flow publish


git kraken : GUI git. Plus cool que source tree quand conflict




Si jamais vous avez supprimé un fichier via un commit Git, ou que vous voulez retourner à une version précédente d'un fichier :
```git checkout ABCD123 -- chemin/vers/le/fichier```
où ABCD123 est la référence du commit vers lequel vous voulez retourner.