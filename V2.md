<div align="right">
  <a href="V2.md">
    <img src="https://img.shields.io/badge/EN-English-252525?style=for-the-badge" alt="English">
  </a>
  <a href="V2_FR.md">
    <img src="https://img.shields.io/badge/FR-Français-252525?style=for-the-badge" alt="Français">
  </a>
</div>

# V2 : le profilé aluminium

La V2 est la version en préparation de mon imprimante 3D CoreXY : un cadre en profilé aluminium, des moteurs hors du caisson chauffé, un plateau sur trois axes, une filtration de l'air, de l'aération pour le caisson, l'électronique à l'arrière et une meilleure optimisation de l'espace. Pour la V1, voir V1.

Je garde quelques objectifs en tête : limiter la masse de la tête, utiliser des composants standards quand les fabriquer n'apporte rien, garder tout démontable et ne pas ajouter de complexité sans gain réel.

*\[Image suggérée : rendu ou capture de la CAO de la V2 (vue d'ensemble), puis une vue éclatée ou un gros plan sur les angles arrière avec les moteurs.\]*

## Tableau des caractéristiques

### Structure et mécanique

| Caractéristique | Valeur |
| --- | --- |
| Structure | Profilé aluminium non taraudé, fixé avec des équerres extérieures |
| Parois transparentes | Polycarbonate (PC) |
| Parois opaques | ACM, avec éventuellement un isolant à déterminer par-dessus |
| Séparation plaques / profilé | Bandes anti-vibrations |
| Cinématique | CoreXY |
| Axe Z | 3 moteurs avec tige filetée, avec 2 tiges de maintien |
| Moteurs CoreXY | Dans les angles arrière, hors du caisson, avec ventilateurs |
| Croisement de courroies | Pièces en ASA |
| Tête | Usinée en CNC (cuivre et aluminium) |
| Changement d'outil | Pas au début, mais tout est dessiné pour. Plusieurs buses ensuite, avec un dock au fond |
| Bobines | Dans des tiroirs sur le dessus, qui s'ouvrent vers l'avant |
| Filtration | Oui |

### Chauffage et thermique

| Caractéristique | Valeur |
| --- | --- |
| Plateau chauffant | Plaque d'aluminium de 6 mm, 300 × 300 mm, avec une plaque chauffante collée dessous (230 V, 750 W), jusqu'à 180 °C |
| Caisson chauffé | Environ 60 °C, conçu pour 70 °C pour avoir de la marge |
| Régulation du caisson | Ventilateurs sous le plateau, qui envoient son air chaud dans le caisson |
| Température max de la buse | 300 °C (résistance plate et allongée ; résistances normales pour le changement de buse) |

### Capteurs

| Caractéristique | Valeur |
| --- | --- |
| Homing | Fins de course physiques |
| Palpage | La buse touche directement le plateau, avec une cellule de charge |

### Matériaux

| Caractéristique | Valeur |
| --- | --- |
| Matériaux à imprimer | ABS, PETG, PP, PC, PC-CF, nylon (PA), PA-CF |

## Liste des composants référencés

La V2 n'est pas encore construite. Cette liste donne les modèles arrêtés et les références. Les caractéristiques sont dans le tableau ci-dessus.

| Composant | Référence |
| --- | --- |
| Profilé aluminium non taraudé | — |
| Polycarbonate (parois transparentes) | — |
| ACM (parois opaques) | — |
| Isolant éventuel sur l'ACM (2 mm maximum) | — |
| Bandes anti-vibrations | — |
| Moteurs et tiges de l'axe Z | — |
| Guidage | MGN9H de 350 mm, MGN12H pour le rail central |
| Extrudeur | [Sherpa Mini](https://github.com/Annex-Engineering/Sherpa_Mini-Extruder) |
| Résistance chauffante de la tête | — |
| Cellule de charge (palpage) | — |
| Plaque d'aluminium du plateau | — |
| Plaque chauffante du plateau | — |
| Ventilateurs du caisson, sous le plateau | — |
| Ventilateurs des moteurs, un par angle arrière | — |

## Historique de construction

La V2 est en préparation : cet historique raconte surtout comment je l'ai pensée, et dans quel ordre j'ai pris mes décisions. Beaucoup de ces choix viennent de ce que j'ai vécu avec la V1.

### La structure et les parois

La V1 est en contreplaqué : il est lourd, il transmet les vibrations et il est difficile d'y aligner les pièces que je fixe dessus (notamment par rapport aux courroies). Pour la V2, je prends du profilé aluminium non taraudé et bon marché. Je ne le taraude pas : je fixe tout avec des équerres extérieures.

Les parois arrière et latérales sont opaques. Les parois transparentes seront en polycarbonate (PC) et les opaques en ACM (panneaux composites aluminium), avec éventuellement un isolant à déterminer par-dessus si c'est nécessaire.

Les plaques doivent être tenues par le cadre en profilé, thermiquement isolantes, légères et pas chères, et ne pas casser au moindre impact ou si je pose les mains dessus. Je vais utiliser des bandes anti-vibrations pour séparer les plaques du profilé, parce que les vibrations des moteurs se sont propagées dans tout le caisson sur la V1. J'ai comparé le polycarbonate (transparent, résistant aux chocs) et l'ACM (rigide, bonne finition, facile à mettre en œuvre), avec, éventuellement ensuite, une couche isolante de 2 mm maximum sur l'ACM, à voir si c'est nécessaire. Les critères sont l'isolation, la tenue mécanique, la masse, le prix, l'usinage et, si possible, la tenue au feu.

### Le plateau et le chauffage du caisson

Je garde le plateau de la V1 : une plaque d'aluminium structurelle, très rigide, avec une plaque chauffante collée dessous. Elle est lourde et a pas mal d'inertie thermique, mais ce n'est pas un problème pour l'axe Z. Je vise environ 60 °C dans le caisson et je le conçois pour 70 °C pour avoir de la marge. Pour le chauffer, des ventilateurs sous le plateau envoient son air chaud dans le caisson. Le plateau est largement assez puissant pour compenser les pertes, et ce sont les ventilateurs qui règlent la température du caisson.

L'axe Z passe à trois moteurs avec tige filetée, avec deux tiges de maintien. Sur la V1, le plateau peut prendre de petites inclinaisons : ce troisième moteur permettra à l'imprimante de les corriger de manière autonome.

### Les moteurs CoreXY

Sur la V1, les deux moteurs sont à l'avant, dans le caisson chauffé, et ils chauffent beaucoup à haute accélération. Pour la V2, j'avais d'abord envisagé de les mettre à l'arrière au milieu avec un refroidissement commun, mais ça prend de la place et complique le jeu de courroies. J'ai finalement décidé de les mettre de chaque côté, à l'arrière, dans les angles.

À cet endroit, la paroi fait comme un escalier pour que le moteur soit en dehors du caisson, au contact de l'extérieur. Un ventilateur sur une paroi souffle sur le moteur, l'air fait un virage à 90° et ressort par la paroi adjacente.

Les pièces du croisement de courroies auraient pu être en nylon ou en PA-CF, mais le PA est sensible à l'humidité et risque de se déformer à long terme sous contrainte. Je prendrai de l'ASA à la place.

Pour le guidage, j'inverse la répartition de la V1 : le rail le plus gros passe au centre, et les rails plus petits et plus longs vont sur les côtés.

*\[Image suggérée : schéma simple de l'angle arrière vu de dessus, avec la paroi en escalier, le moteur à l'extérieur et la flèche d'air qui tourne à 90°.\]*

### L'électronique

Sur la V1, l'électronique est sous le caisson. Sur la V2, elle passe à l'arrière. Sur la V1, j'ai ajouté un disjoncteur différentiel, mais il est redondant et ne sera probablement pas repris.

### Les bobines

J'avais pensé stocker les bobines à l'intérieur du caisson chauffé, mais c'est trop juste pour le PLA et trop difficile d'accès. Elles seront finalement en dehors du caisson, sur le dessus de l'imprimante, dans des tiroirs qui s'ouvrent vers l'avant, alors que la bobine est posée sur un tourniquet sur la V1.

### La tête d'impression

La tête est un ensemble mécanique usiné en CNC (cuivre et aluminium), avec des pièces sur mesure et des composants standards du commerce : résistance chauffante, capteur de température, buse, liaisons thermiques, extrudeur et supports. J'utilise une résistance plate et allongée, compacte et facile à intégrer. L'extrudeur reste compact pour limiter la masse sur la tête.

### Le changement de buse

Les premières versions de la V2 n'auront pas de changement d'outil, mais tout est dessiné pour. La V2 aura ensuite plusieurs buses, avec le dock de buses au fond de l'imprimante. J'utiliserai des résistances normales, et l'extrudeur aura un système où les dents s'ouvrent pour libérer ou reprendre le filament au changement de buse.

### Le homing et le palpage

Sur la V1, j'ai remplacé les fins de course physiques par du sensorless homing pour simplifier le câblage et les pièces 3D, mais en cas de blocage de la buse l'imprimante croit être à zéro. Sur la V2, je reviens donc à des fins de course physiques.

Pour le palpage en Z, la buse touche directement le plateau, avec une cellule de charge placée dans le chemin des efforts entre le chariot X et le mécanisme de changement d'outil. J'ai peu d'informations sur cette partie, je la détaillerai quand je l'aurai testée.

### Les matériaux

La V2 imprimera de l'ABS et du PETG comme la V1, et je voudrais pouvoir imprimer aussi des matériaux techniques : PP, PC, PC-CF, nylon (PA) et PA-CF.

### Ce qu'il me reste à faire

- choisir l'isolant éventuel à ajouter sur l'ACM ;
- finaliser la tête d'impression ;
- mettre au point le changement de buse et la sélection du filament ;
- tester le palpage par cellule de charge ;
- documenter les pièces et les fichiers de fabrication.
