# Imprimante 3D CoreXY DIY

Voici mon imprimante 3D CoreXY faite maison, pour imprimer à chaud (PP, ABS, PETG). La V1, en contreplaqué, est celle avec laquelle j'imprime aujourd'hui. Je prépare la V2, en profilé aluminium, à partir de ce que la V1 m'a appris. Je décris ici comment elles sont faites, pourquoi j'ai fait ces choix, et ce qui a posé problème.

<p align="center">
  <img src="Pictures/20261201_165849.jpg" width="500">
</p>

## Les deux versions en bref

|  | V1 (actuelle) | V2 (en préparation) |
| --- | --- | --- |
| Structure | Caisson contreplaqué 19 mm, 494 × 470 × 578 mm | Profilé aluminium |
| Cinématique | CoreXY | CoreXY |
| Parois | Contreplaqué | Polycarbonate (transparentes) et ACM (opaques) |
| Caisson chauffé | 60 °C sans ventilation, 70 °C avec ventilation à fond | Environ 60 °C, conçu pour 70 °C pour avoir de la marge, géré par des ventilateurs sous le plateau |
| Plateau | 6 mm, 230 V, 750 W, 300 × 300 mm, jusqu'à 180 °C | 6 mm, 230 V, 750 W, 300 × 300 mm, jusqu'à 180 °C |
| Axe Z | 2 tiges filetées et 2 tiges de maintien | 3 moteurs avec tige filetée et 2 tiges de maintien |
| Moteurs CoreXY | Dans le caisson, les deux à l'avant | Dans les angles arrière, hors du caisson |
| Vitesse d'impression | 200 mm/s | - |
| Vitesse max | 1000 mm/s | - |
| Accélération d'impression | 8000 mm/s² | - |
| Accélération max | 12 000 mm/s² | - |
| Électronique | Sous le caisson | À l'arrière |
| Homing et palpage | Sensorless homing, capteur à induction | Fins de course physiques, buse au contact du plateau |
| Bobines | Posées sur des tourniquets au-dessus de l'imprimante | Sur le dessus, dans des tiroirs qui s'ouvrent vers l'avant |
| Filtration | Aucune | Oui |
| Changement de buse | Aucun | Plusieurs buses à terme |

## V1 : le caisson en contreplaqué

La V1 est un caisson fermé en contreplaqué, avec une cinématique CoreXY et un caisson chauffé. Je la décris en deux temps : ses caractéristiques et les raisons de mes choix, puis les problèmes que j'ai rencontrés et ce que j'ai essayé, qui m'amènent à la V2.

### Caractéristiques et choix

#### Structure

Le caisson est en contreplaqué de 19 mm et mesure 494 × 470 × 578 mm. Le plateau est un contreplaqué de 10 mm guidé par deux tiges filetées et deux tiges de maintien, une de chaque côté. Il peut s'incliner un peu à la main d'avant en arrière : c'est un défaut, pas une fonctionnalité.

Les bobines sont posées sur des tourniquets au-dessus de l'imprimante.

#### Électronique

- Deux alimentations séparées : une 5 V / 30 W et une 24 V / 480 W.
- La 5 V alimente le Raspberry Pi 4 (4 Go). J'ai d'abord utilisé un Pi 3, mais il tenait difficilement et je suis vite passé au Pi 4.
- La 24 V alimente les quatre moteurs NEMA 17 et la carte [BigTreeTech Octopus v1.1](https://github.com/bigtreetech/BIGTREETECH-OCTOPUS-V1.0) (drivers TMC2209).
- Le plateau de 750 W est alimenté directement en 230 V par un relais statique (SSR). La carte ne fait que piloter le SSR avec un signal, donc l'alimentation 480 W suffit largement.
- Le Raspberry Pi est toujours allumé (alimentation séparée). Je peux m'y connecter à tout moment et lui demander, grâce à ses GPIO, d'allumer ou d'éteindre l'alimentation 480 W avec un SSR, donc de mettre l'imprimante sous tension ou hors tension quand je veux.
- Une caméra est branchée sur le Pi. Au tout début, je l'ai testée en enregistrant une image toutes les 30 secondes sur une clé USB, pour suivre l'impression sans dépendre du PC.

#### Logiciel

Je fais tourner Klipper. J'ai commencé avec Fluidd puis je suis passé à Mainsail : les deux se ressemblent, mais je préfère Mainsail. Je découpe les pièces avec OrcaSlicer, et un accéléromètre sert à régler l'input shaper.

#### Plateau et chauffage du caisson

Le plateau fait 300 × 300 mm, 6 mm d'épaisseur, en 230 V et 750 W. Mon premier plan était un plateau 24 V adapté à l'Octopus (300 W max, 235 × 235 mm), mais la consommation, la vitesse de chauffe et la température maximale m'ont fait choisir le 230 V. Il monte jusqu'à 180 °C.

Le caisson atteint 60 °C sans ventilation et 70 °C avec ventilation à fond. Seuls les moteurs NEMA 17 sont dans le caisson chauffé. L'électronique est dans un compartiment séparé en dessous, refroidi par des ventilateurs. J'ai branché le ventilateur de l'alimentation 480 W en 12 V au lieu de 24 V pour réduire le bruit, et une sonde de température a confirmé que le refroidissement n'en souffrait pas vraiment.

Pour les pièces, un ventilateur refroidit le filament à la sortie de la buse et un autre refroidit le bloc de refroidissement de la tête.

#### Tête et mécanique

L'extrudeur est une variante du Sherpa Mini que j'ai dessinée moi-même. Pour le guidage, la V1 utilise des rails MGN12H sur les côtés et un MGN9H au centre. Il n'y a pas de changement d'outil.

#### Composants utilisés

Quelques-uns des composants que j'ai utilisés sur la V1 :

- hotend Bambu Lab X1/X1C ;
- capteur inductif Tenstar Robot LJ12A3-4-Z/BX, pour le palpage ;
- accéléromètre BigTreeTech S2DW (LIS2DW), pour réduire le ghosting ;
- ventilateur de buse Sunon MF50152VX-1L01C-S99, 1,95 W ;
- ventilateur du radiateur Sunon KDE2405PFB1-8, 1 W.

#### Réglages et performances

Mes tout premiers essais, sur un simple cadre CoreXY pour tester le concept, ont atteint 20 000 mm/s². Sur la V1, je n'ai jamais dépassé 12 000 mm/s², car les moteurs chauffent déjà beaucoup. J'imprime à 200 mm/s avec 8000 mm/s² d'accélération, et les limites sont de 1000 mm/s et 12 000 mm/s².

Pour l'input shaper, l'accéléromètre est monté à l'envers, avec l'axe X du capteur tourné vers moi quand je suis devant l'imprimante. L'`axes_map` est réglé sur `-y, -x, -z`. Résultats actuels de `SHAPER_CALIBRATE` :

| Axe | Config actuelle |
| --- | --- |
| X | 2hump\_ei à 106,4 Hz |
| Y | mzv à 57,6 Hz |

<p align="center">
  <img src="Pictures/shaper_calibrate_x.png" width="49%">
  <img src="Pictures/shaper_calibrate_y.png" width="49%">
</p>

### Problèmes rencontrés et pistes pour la V2

Voici ce qui ne s'est pas bien passé sur la V1, ce que j'ai essayé, et ce que j'en ai retenu pour la V2.

#### Plateau qui s'incline

Le plateau peut prendre de petites inclinaisons. C'est ce qui justifie, sur la V2, un troisième moteur avec tige filetée : il permettra aussi à l'imprimante de corriger de petites inclinaisons de manière autonome.

#### Vibrations et bruit des moteurs

Le bruit vient surtout des moteurs NEMA 17 : leurs vibrations se propagent au caisson, qui joue la caisse de résonance. Au toucher, c'est la tige centrale du CoreXY qui vibre le plus, puis le caisson en bois. J'ai essayé plusieurs choses :

- au début, une pièce imprimée en PETG de 5 mm entre les moteurs et le contreplaqué, insuffisante pour isoler ;
- ensuite des silent blocs sous les moteurs, qui ont très bien marché, mais les vibrations passent alors par les courroies et augmentent avec leur tension ;
- des essais sur l'intensité d'alimentation des moteurs pour réduire les vibrations, avec un passage de 1,2 A à 1,0 A.

Les moteurs chauffent aussi beaucoup à 12 000 mm/s², ce qui m'a empêché d'aller plus haut. Pour la V2, je sors donc les moteurs du caisson chauffé, et je mise sur des plaques séparées du profilé par des bandes anti-vibrations.

#### Bruit du plateau

Le plateau faisait aussi un bruit aigu, surtout en haut de course et à la descente. Du WD-40 l'a réglé.

#### Homing sans capteur

J'ai d'abord utilisé des fins de course physiques, puis je suis passé au sensorless homing (StallGuard des TMC2209) pour simplifier le câblage et les pièces 3D. Le défaut, c'est qu'en cas de blocage de la buse, l'imprimante croit être à zéro. Je reviendrai donc à des capteurs physiques sur la V2.

#### Le plateau en 230 V

Le 230 V ajoute des contraintes de sécurité. Au début, le plateau n'était pas relié à la terre et il y avait de l'électricité statique. J'ai ajouté un disjoncteur différentiel dans l'imprimante. Il est redondant et ne sera probablement pas repris dans la V2. Je vois aussi des oscillations sur la sonde de température du plateau, parce que les câbles d'alimentation et de la sonde passent en parallèle.

#### Température de la buse

Plusieurs calibrations PID n'ont pas suffi : la température oscille encore de -1 à +2,5 °C autour de la consigne. Sur un essai à 250 °C dans Mainsail, j'ai vu environ ±2 °C d'oscillation, jusqu'à 80 % de puissance à la montée et un dépassement à 252,5 °C. Dans le cadre de l'impression, cela reste cependant sans conséquence.

#### Structure en contreplaqué

Quelques petites fissures sont apparues dans le contreplaqué. L'imprimante n'était pas terminée et a été transportée plusieurs fois, dont trois jours sur la banquette arrière d'une voiture. C'est seulement esthétique, mais le bois reste une bonne raison de passer au profilé aluminium.

## V2 : le profilé aluminium

La V2 reprend le principe de la V1 et corrige ce qui n'a pas bien marché : une structure plus rigide, moins de vibrations, une meilleure gestion de la thermique, de l'aération pour le caisson, un plateau sur trois axes, une filtration de l'air et une meilleure optimisation de l'espace, avec le déplacement de l'électronique de dessous vers l'arrière. Je garde quelques principes en tête : limiter la masse de la tête, utiliser des composants standards quand les fabriquer n'apporte rien, garder tout démontable et ne pas ajouter de complexité sans gain réel.

### Structure

Le profilé est non taraudé et bon marché. Je ne le taraude pas : je fixe tout avec des équerres extérieures.

### Parois

Les parois arrière et latérales sont opaques. Les parois transparentes seront en polycarbonate (PC) et les opaques en ACM (panneaux composites aluminium), avec éventuellement un isolant à déterminer par-dessus si c'est nécessaire.

Les plaques doivent être tenues par le cadre en profilé, thermiquement isolantes, légères et pas chères, et ne pas casser au moindre impact ou si je pose les mains dessus. Je vais utiliser des bandes anti-vibrations pour séparer les plaques du profilé. Je compare le polycarbonate (transparent, résistant aux chocs) et l'ACM (rigide, bonne finition, facile à mettre en œuvre), avec une couche isolante de 2 mm maximum sur l'ACM. Les critères sont l'isolation, la tenue mécanique, la masse, le prix, l'usinage et la tenue au feu.

### Plateau et chauffage du caisson

Le plateau est le même que sur la V1 : 6 mm, 230 V, 750 W, 300 × 300 mm, jusqu'à 180 °C. Je vise environ 60 °C dans le caisson et je le conçois pour 70 °C pour avoir de la marge. Pour le chauffer, des ventilateurs sous le plateau envoient son air chaud dans le caisson. Le plateau est largement assez puissant pour compenser les pertes, et ce sont les ventilateurs qui règlent la température du caisson.

L'axe Z passe à trois moteurs avec tige filetée, avec deux tiges de maintien.

### Moteurs CoreXY

Sur la V1, les deux moteurs sont à l'avant, dans le caisson chauffé. Pour la V2, j'avais envisagé de les mettre à l'arrière au milieu avec un refroidissement commun, mais ça prend de la place et complique le jeu de courroies. J'ai finalement décidé de les mettre de chaque côté, à l'arrière, dans les angles.

À cet endroit, la paroi fait comme un escalier pour que le moteur soit en dehors du caisson, au contact de l'extérieur. Un ventilateur sur une paroi souffle sur le moteur, l'air fait un virage à 90° et ressort par la paroi adjacente.

Les pièces du croisement de courroies auraient pu être en nylon ou en PA-CF, mais le PA est sensible à l'humidité et risque de se déformer à long terme sous contrainte. Je prendrai de l'ASA à la place.

Pour le guidage, je prévois du MGN9H de 350 mm et un MGN12H pour le rail central, à l'inverse de la V1.

### Bobines

J'avais pensé stocker les bobines à l'intérieur du caisson chauffé, mais c'est trop juste pour le PLA et trop difficile d'accès. Elles seront finalement en dehors du caisson, sur le dessus de l'imprimante, dans des tiroirs qui s'ouvrent vers l'avant.

### Tête d'impression

La tête est un ensemble mécanique usiné en CNC (cuivre et aluminium), avec des pièces sur mesure et des composants standards du commerce : résistance chauffante, capteur de température, buse, liaisons thermiques, extrudeur et supports. J'utilise une résistance plate et allongée, compacte et facile à intégrer, utilisable jusqu'à 300 °C. L'extrudeur reste le Sherpa Mini, compact pour limiter la masse sur la tête.

### Changement de buse

Les premières versions de la V2 n'auront pas de changement d'outil, mais tout est dessiné pour. La V2 aura ensuite plusieurs buses, avec le dock de buses au fond de l'imprimante. J'utiliserai des résistances normales, et l'extrudeur aura un système où les dents s'ouvrent pour libérer ou reprendre le filament au changement de buse.

### Homing et palpage

Sur la V2, je reviens à des fins de course physiques. Pour le palpage en Z, la buse touche directement le plateau, avec une cellule de charge placée dans le chemin des efforts entre le chariot X et le mécanisme de changement d'outil. J'ai peu d'informations sur cette partie, je la détaillerai quand je l'aurai testée.

### Matériaux

La V2 imprimera de l'ABS et du PETG comme la V1, et je voudrais pouvoir imprimer aussi des matériaux techniques : PP, PC, PC-CF, nylon (PA) et PA-CF.

## Conclusion

La V1 fonctionne et m'a surtout servi de banc d'essai : la plupart des choix de la V2 viennent de ses défauts. Il me reste à faire :

- choisir l'isolant éventuel à ajouter sur l'ACM ;
- finaliser la tête d'impression ;
- mettre au point le changement de buse et la sélection du filament ;
- tester le palpage par cellule de charge ;
- documenter les pièces et les fichiers de fabrication.

À côté de l'imprimante, j'ai deux projets complémentaires :

- un séchage de filament « en ligne » (projet GitHub séparé, preuve de concept en cours) : l'air du ventilateur du radiateur, légèrement chauffé, est envoyé vers le tube PTFE du filament au lieu d'être évacué, puis l'air humide ressort par le filtre, s'il y en a un ;
- un classifieur d'avancement et d'échec d'impression : un modèle PyTorch (transfer learning sur MobileNetV3) et un modèle YOLO séparé (AI\_Piece\_Locator) qui détecte la pièce et zoome dessus, avec des images d'entraînement rangées chacune dans son dossier, avec un `label.json` qui donne sa classe.
