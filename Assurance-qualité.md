## Introduction

_**Qu'est-ce que l'assurance qualité ?**_

Donner l'assurance à vos clients que votre produit/service est de qualité.
Ce n'est pas obligatoire, mais cela donne confiance.
Il s'agit également d'assurer un certain nombre de standard. (ex: en agroalimentaire, garantie de ne pas trouver de cheveux dans ta pizza)


_**Pourquoi est-ce utile?**_

Parce que les humains aiment être rassurer par rapport à ce qu'il mange. On a donc envie d'être rassuré par rapport à ce que l'on consomme, avec l'assurance du fabriquant.

Il existe donc des _Manuel d’assurance qualité_. A l’international, les standard sont définie par la norme ISO-xxxx ([ISO-9000](http://asq.org/learn-about-quality/iso-9000/overview/overview.html) en informatique / [Site de ISO](https://www.iso.org/files/live/sites/isoorg/files/archive/pdf/en/selection_and_use_of_iso_9000_family_of_standards_2016_en.pdf)) et en Europe le EFQM.
En gros, vous devez faire au mieux avec ce dont vous disposez.
Être reconnu par les gens du milieu.


_**Quelles normes nous intéresse ?**_

En tant que GameDev, on est soumis à plusieurs normes : celles des développeur software, mais aussi celles de l’entreprise commanditant le jeu (ex: Nintendo).

_**Type de normes**_

spécification
analyse et essais
Quality management systems


_**Pourquoi se renseigner sur les normes ?**_

Parce que il faut rassurer les investisseurs potentiels (éditeurs, financements publiques, etc.). Cela implique d'avoir un analyste qualité dans l'entreprise.


_**Comment fidéliser le client ?** (domaine des jeux vidéo)_

Avec une console de jeu. Et en respectant ses engagement qualité.

***

*Référentiel de qualité*

Réglementations (locales). Elles sont actuellement en cours d'élaboration en Europe concernant les jeux vidéo.


## Comment créer une charte de qualité :

1) que tous les corps de métier soit représenté dans l'entreprise (scénariste, manager, personnel d'entretient, etc.)
2) lister les engagements de l'entreprise pour assurer la qualité
3) lister les action effectuées pour assurer la qualité
Elle doit être claire, concise (+/- 10 engagements), compréhensible par tous, ne pas contenir de condition de vente ou publicité.

C'est un énorme avantage pour fidéliser le client.

## Certifications

Un organisme **extérieur à l’entreprise** certifie que le service/produit est de qualité suffisante. 

La [CE](https://en.wikipedia.org/wiki/CE_marking) est obligatoire pour la circulation en Europe (ceci n'a de sens que si on vend des jeux en boite), et doivent être refait chaque année.


### Les certifications ISO
[Site de ISO](https://www.iso.org/home.html)

Méthode de management de la qualité

Les deux plus connues sont la [9001](https://www.iso.org/iso-9001-quality-management.html) (processus au bénéfice du client) et la [14001](https://www.iso.org/iso-14001-environmental-management.html) (management ayant une approche environnementale).

### Autres

Eco label européen 
Key Mark : Produit ok pour l'Europe

Les certifications doivent être renouvelées tous les 3 ans.

## Le Contrôle qualité

(se fait sur le produit)

Est-ce que le produit/service respecte les normes légale/qualité/charte de l'entreprise?

_**Comment ça se fait ?**_
Avec un contrôleur qualité qui contrôle la qualité des composants et matière premières, la qualité du travail, et la qualité du produit finit. Il rédige ensuite un rapport concernant les problèmes et améliorations possibles.

Chaque produit peut être : 
* confome
* non conforme avec possibilité de retouche
* à détruire

Le contrôle de qualité est (en gros) obligatoire pour les produits exportés (réglementations locales).

## L'audit Qualité

(se fait sur l'entreprise)

L'audit peut être externe ou interne.
Audit inter-service (cohésion de groupe), audit d'amélioration (fait par des professionnel, pour aider un service n'atteingant pas ses objectif), audit de sécurité (par des pro,), audit surprise, audit de certification (fait pat ISO et/ou EFQM)


# Dans l'industrie du jeux vidéo

QA testing

Organismes
* ISEB
* ISQTB
* CFTL
* CTAL
* ISQI (qui donne le CAT)

* ASQE


## Tests
1) statique : se fait sans le code, généralement à grande échelle
2) dynamique : se fait avec le code sous les yeux, avec possibilité de le modifier au fur et à mesure

1) White box : on fait tester par qqun qui s'y connait en code, et sait donc identifier le problème
2) Black box : on fait tester par des gens n'ayant aucune connaissance en codage, ou en programmation (permet de détecter les erreurs non détectées par les biais des codeurs)

Types de tests : 
1)
2) test d'intégration
3) test du système de fonctionnalités
4) test d'acceptation opérationnel (V alpha, V beta)

1) test d'installation
2) test de compatibilité
3) test sanity (= pour voir si tous les anciens bugs ont été corrigées)
4) test smoke (= pour voir si toutes les fonctionnalités de base fonctionnent)
5) test de régression (se fait quand des grosses modif ont été faites dans le code)
