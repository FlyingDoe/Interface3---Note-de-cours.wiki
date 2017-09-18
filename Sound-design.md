_Page en cours de rédaction_

# Aspect pratique

### Où et quand
```
11/09 PM (I3) Théorie
18/09 PM (I3) Prépa enregistrement
19/09 -- (ISIB) Enregistrement
02/10 -- (ISIB) Enregistrement
05-10 -- (ISIB) Enregistrement
09/10 -- (I3) Montage
10/10 -- (I3) Montage
```

ISIB 
[Rue Royale 150,
1000 Bruxelles](https://www.google.be/maps/place/Rue+Royale+150,+1000+Bruxelles/@50.8504903,4.3657228,123a,35y,266.4h,45t/data=!3m1!1e3!4m5!3m4!1s0x47c3c37e8c1ae4c3:0xc3a3fe0388b3ff34!8m2!3d50.8505269!4d4.3642391)
(STIB arrêt Congrès)

A l'entrée sur la gauche, il y a des escaliers qui descendent, et là, la cafétéria sur la gauche, attendre là. Ca commence à 8h45.

Être là **à l'heure**.

### Matériel
Amener un **casque/écouteurs** (casque c'est mieux) et une **clef USB avec _beaucoup de place_/Disque dur externe**.
Amener des objets dont on souhaite capter le son (outils, instruments, jouets, etc.).

On sera divisée en 6 groupes de 2 ou 3 personnes.

### 4 activités

A1 instrument logiciels (studio photo au -3)

A2 instrument acoustiques & voix (studio son au -3)

A3 génération de son (Tenori-On, iPad, Digitakt, OP1, un ordinateur pour enregistrer le tout) (salle près de la cafetariat au -1)

A4 2 enregistreurs portables (en extérieur)



# Aspect théorique

## La physique du son
Le son, c'est une vibration se déplaçant dans la matière, c'est à dire un changement de pression. Le son ne peut pas se propager sans support matériel (air, eau, métal, etc.).

### Onde et volume.
L'unité de mesure du volume sonore est le décibel (dB). Le volume se calcule par un rapport de pression entre le seuil d'audibilité (0 db) et le son perçu, sur une échelle logarithmique.

![échelle de dB](http://staloa.free.fr/images/bruit.jpg)

80-90 dB commence à être inconfortable. Au delà de 100 db, le son devient douloureux, 120 db dangereux, 140 dB lésions immédiates et irréversibles.


Dans les studio d'enregistrement, on utilise rarement cette échelle commun. À la place, on fixe le 0 dB au son de référence que l'on souhaite. Par exemple, en son numérique, on fixe à 0 db le son _maximum_, et l'échelle devient uniquement négative.

En théorie, 2 x plus fort, c'est 6 dB (= pression du son 2 x plus forte). Mais l'oreille ne perçoit réellement le son comme 2 x plus fort qu'après 10 db.

**Qu'est ce qui caractérise une onde ?**
Le son est une onde,
- période t
- amplitude A
- fréquence = 1/t Hz (1 Hertz = 1 battement / seconde)

Les fréquence audibles vont +/- de [50 Hz à 20 000 Hz](https://youtu.be/qNf9nzvnd1k). La fréquence maximum baisse pour chacun avec l'âge.


Au delà de 20 kHz, on passe dans les ultrasons. Nous ne les entendons pas, mais beaucoup d'autres animaux les entendent et les utilisent pour communiquer.

En deçà de 50 Hz, infrasons/infra-basses. On ne les entend pas, mais on les ressent physiquement, ce qui peut être très désagréable (vomissement, voire même blessures internes).

440 Hz, c'est le là de référence utilisé pour accorder les instruments.


En son, tout particulièrement en Sound Design, on évite les sinusoïde parfaite, car d'un point de vue sonore, elles ne sont pas très intéressantes. En revanche, le son composé de plusieurs sinusoïdes devient intéressant. On peut analyser se son par son spectrogramme, et comment un son évolue en fonction du temps.

**Qu'est ce qu'on bruit (≠ son)?** Un son qui va aller sur toutes les fréquences, de manière aléatoire. Il existe de nombreuses définition de différents type de son (bruit blanc, bruit rose, etc.).

Comme en peinture, on peut travailler de manière additive ou de manière soustractive.

## Capture de sons
La première étape est de capturer la vibration du son.
- *Microphone* : il existe de nombreux type de micro, marques et modèle, qui ne donneront pas du tout le même rendu.
- *Piezzo*: 2 pastilles collées l'une sur l'autre, reliées par un fil électrique et isolées. Lors des vibrations, il va y avoir une déférence de potentiel, mesurable. C'est très efficace pour enregistrer le son dans l'eau, sur des rails de train, les tables, etc.

Problème, même quand il n'y a pas de bruit, ils vont vibrer un peu, ce qui va causer un bruit. Pour éviter cela, il faut s'assurer d'avoir un rapport signal/bruit très élevé, afin de le bruit soit caché par le signal enregistré. Pour cela, il faut **se placer extrêmement près de la source**.

Ensuite, il faut penser à amplifier le signal, car les vibration captée ne sont pas assez fortes pour être exploitables. Il est important d'avoir un bon amplificateur, c.à.d. qui n'amplifie que le signal, sans amplifier le bruit, et sans rajouter de bruit de lui même.

## Numérisation du son
**1) Échantillonnage (ou "sampling"):** On numérise le son. En analogique/réel, le son varie de manière continue. en numérique, on dispose d'un ensemble de point. Échantillonner, c'est mesure la valeur de l'amplitude à un temps donné. Il est donc important d'échantillonner à une bonne fréquence pour ne pas perdre d'information.

**2) Fréquence:** Il faut au minimum 2 x la fréquence maximale enregistrée, c.à.d. 40 kHz (en pratique, 44.1 kHz). En dessous, la qualité de son se dégrade (ex : communication GSM). En studio, on enregistre à minimum 48 kHz, idéalement 96 kHz, et certains vont jusque 192 kHz. Lorsque l'on choisi sa fréquence d'enregistrement, il fout penser à qui est destiné le fichier : si c'est pour un jeu vidéo de base, 48 kHz est suffisant, puisque il sera diffusé sur des écouteurs/baffles basiques/un peu naze.

**3) Résolution:** 48 kHz, 24 bits de résolution.

**4) Quantification:** morceau de 1 minutes (= 60 secondes), à 48 kHZ, à 24 bits (3 octets), en stéréo (double entrée), ce qui fait 60 \* 48 000 \* 3 \*2 = 17 Mo / minutes.

**5) Sauvegarde:**  elle se fait en général en format AIFF/WAV, qui sont non compressés. Il est possible ensuite de compresser en FLAC sans perdre d'information (facteur de compression 2 ou 4, plus si le son est très pur). Enfin, le MP3 comprime très fort, sans perdre _trop_ d'information. Mais ! Qui dit compression dit décompression, ce qui prend du temps de calcul durant le jeu.

**6) Restitution:** il faut d'abord le reconvertir de digital vers analogique. Le DAC sort un signal analogique faible, qui passe dans un ampli, avant d'être envoyé vers une sortie audio (casque, baffle).

L'important dans tout ceci est la qualité de la chaîne. La qualité sonore est toujours nivelée par le bas. Il est inutile d'avoir un micro de qualité professionnelle si c'est pour que l'ampli ruine la qualité du signal. Or, chacun de des composant de bonne qualité coûte un minimum de 1000€ pièce !


**Problème de phase**

Un signal déphasé, est un signal légèrement décalé.

![Signaux déphasés](https://upload.wikimedia.org/wikipedia/commons/d/d5/Sinus_dephase_90.gif)

Cela permet, en association avec l'amplitude, de jouer sur la spatialisation gauche-droite. En jouant sur les basses-aigus, on peut donner l'illusion avant-arrière.

La phase pose problème lorsque le déphasage est égal à la moitié de la période, les sons s'annulent. Ceci peut être exploité pour supprimer les sons parasites.

![Signaux déphasés](https://upload.wikimedia.org/wikipedia/commons/c/c8/Sinus_en_opos_phase.gif)


## Synthèse de sons
Création de sons de manière digitale.

1) Additive : sources sonores (généralement sinusoïdales), que l'on combine (ex : son d'orgue).
2) FM : Modulation de fréquence. Modification très rapide de la fréquence sur une seule sinusoïde.
3) Soustractive : on prend un son trop riche, et on en retire. On prend un bruit blanc et on lui rajoute des filtre.
4) Granulaire : se base sur un sample, dont on va lire un tout petit morceau, ce qui crée un nouveau son (ex : électricité).
5) Sample : on prend une source analogie, et on retravaille ce qui existe déjà.

## Effets
1) Filtres/EQ : on booste/réduit les aigus/basses.
2) Compresseur : diminue le son quand ça va trop fort.
3) Limiteur : empêche le son de dépasser un certain volume (idéal pour protéger vos oreilles & enceintes).
4) Noise Gate : en dessous d'un certain niveau, il met le niveau à zéro (utile pour l'enregistrement de voix).
5) Delay : son répété avec un décalage et plus faible (ex : écho à la montagne).
6) Reverb : crée de la réverbération. attention en pas en abuser.
7) DeEsser : diminuer les sons sifflant et plausibles ("s" et "p"), à mettre sur les voix.

## Montage & mixage


### Logiciels
- Digital Audio Workstation ([Reaper](https://www.reaper.fm/))
- Plugins (effets & synthèse ajoutés au DAW)
- Synthétiseurs (ajoutés au DAW)
- Sampler (on part d'un sample qu'on joue a différentes fréquence)

### Matériel
- BeatBox
- Synthétiseurs
- Séquenceur (font des boucles)
- Instruments acoustiques
- Objets sonores
- (teenage engeneer : OP-1, elektron : digitakt, tenori-on, Sony pcm D100)

# Travail du Reapser
## de manière additive
### Oscillateur
Génération de son avec le système ADSR, pour lequel on peut moduler : 
- la fréquence entre 50 Hz et 20 kHz
- la forme des ondes
- l'amplitude des ondes

![Formes d'ondes](http://uenics.evansville.edu/~amr63/equipment/scope/graphics/terminologIl09.gif)
![ADSR](https://blog.landr.com/wp-content/uploads/2016/10/ASDR-01.jpg)

Et on le remixe avec d'autres oscillateurs pour enrichir le son.

### Filtre
Ne laisse passer qu'un certain ensemble de fréquences.
Généralement, on parle de passe-haut (ne laisse passer que les fréquences hautes), ou passe-bas (ne laisse passer que les fréquences basses).

### Effets
- *Delay* : prend le son à la sortie et le réinjecte avec un délai
- *Reverb* : reproduit la réverbération d'un environnement, de manière artificielle
- ** : 

## de systèse
- *synthèse granulaire* on prend un sample existant, et on va en lire des morceaux un peut partout
- *physical model* on génère un son en se basant sur les caractéristique physique d'un instrument existant


# Utiliser Reaper
## Reaper, qu'est ce que c'est ?
C'est une Digital Audio Workstation (DAW), tel que Protools, Logic, Appleton-live. Il s'adapte à votre carte audio, contrairement à d'autres DAW.

![Reaper01](../blob/master/Ressources/REAPER1.png?raw=true)
![Reaper02](../blob/master/Ressources/REAPER2.png?raw=true)
![Reaper03](../blob/master/Ressources/REAPER3.png?raw=true)

Quand la piste est prête, convertir de MIDI vers fichier son : _Item -> Apply track/take FX to item as new take_ pour rendre le fichier exploitable.