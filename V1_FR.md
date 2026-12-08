<div align="right">
  <a href="V1.md">
    <img src="https://img.shields.io/badge/EN-English-252525?style=for-the-badge" alt="English">
  </a>
  <a href="V1_FR.md">
    <img src="https://img.shields.io/badge/FR-Français-252525?style=for-the-badge" alt="Français">
  </a>
</div>

# V1 : le caisson en contreplaqué

La V1 est la version avec laquelle j'imprime aujourd'hui. C'est un caisson fermé en contreplaqué, avec une cinématique CoreXY. Cette page détaille ses caractéristiques, ses composants et la façon dont je l'ai construite, avec les problèmes que j'ai rencontrés. Pour la V2, voir V2.

*\[Image suggérée : photo d'ensemble de la V1, puis une photo de l'intérieur du caisson (tête, moteurs, plateau) et une du compartiment électronique.\]*

## Tableau des caractéristiques

### Performances

| Caractéristique | Valeur |
| --- | --- |
| Vitesse d'impression | 200 mm/s |
| Vitesse max | 1000 mm/s |
| Accélération d'impression | 8000 mm/s² |
| Accélération max | 12 000 mm/s² |

### Structure et mécanique

| Caractéristique | Valeur |
| --- | --- |
| Structure | Caisson fermé en contreplaqué de 19 mm |
| Dimensions | 494 × 470 × 578 mm |
| Cinématique | CoreXY |
| Axe Z | 2 tiges filetées et 2 tiges de maintien (une de chaque côté) |
| Support du plateau | Contreplaqué de 10 mm |
| Moteurs | 4 moteurs NEMA 17 : 2 pour le CoreXY, à l'avant, et 2 pour l'axe Z (42 N·cm) |
| Bobines | Posée sur un tourniquet au-dessus de l'imprimante |

### Chauffage et thermique

| Caractéristique | Valeur |
| --- | --- |
| Plateau chauffant | Plaque d'aluminium de 6 mm, 300 × 300 mm, avec une plaque chauffante collée dessous (230 V, 750 W), jusqu'à 180 °C |
| Caisson chauffé | 60 °C sans ventilation, 70 °C avec ventilation à fond. Seuls les moteurs sont à l'intérieur |
| Température max de la buse | — (testée jusqu'à 250 °C) |
| Régulation de la buse | Oscillation de -1 à +2,5 °C autour de la consigne |

### Électronique et logiciel

| Caractéristique | Valeur |
| --- | --- |
| Ordinateur | Raspberry Pi 4 (4 Go) |
| Alimentations | 5 V / 30 W (Raspberry Pi) et 24 V / 480 W (moteurs et carte) |
| Alimentation du plateau | 230 V directement, piloté par un relais statique (SSR) |
| Firmware | Klipper |
| Interface | Mainsail |
| Slicer | OrcaSlicer |
| Timelapse | Moonraker-Timelapse |

### Capteurs

| Caractéristique | Valeur |
| --- | --- |
| Homing | Sensorless homing (StallGuard des TMC2209) |
| Palpage | Capteur à induction |

### Matériaux

| Caractéristique | Valeur |
| --- | --- |
| Matériaux imprimés | ABS, PETG |

## Liste des composants référencés

Cette liste donne les modèles et les références. Les caractéristiques (puissances, dimensions, performances) sont dans le tableau ci-dessus.

### Électronique

| Composant | Référence |
| --- | --- |
| Carte de contrôle | [BigTreeTech Octopus v1.1](https://github.com/bigtreetech/BIGTREETECH-OCTOPUS-V1.0) |
| Drivers moteurs | TMC2209 |
| Ordinateur | Raspberry Pi 4 |
| Alimentation 5 V | — |
| Alimentation 24 V | — |
| Relais statique (SSR) | — |
| Disjoncteur différentiel | — |
| Caméra | — |

### Mécanique et plateau

| Composant | Référence |
| --- | --- |
| Moteurs | NEMA 17 |
| Guidage latéral | MGN12H |
| Guidage central | MGN9H |
| Silent blocs sous les moteurs | — |
| Tiges filetées et tiges de maintien (axe Z) | — |
| Plaque d'aluminium du plateau | — |
| Plaque chauffante du plateau | — |

### Tête d'impression et capteurs

| Composant | Référence |
| --- | --- |
| Hotend | Bambu Lab X1/X1C hotend |
| Extrudeur | Variante du [Sherpa Mini](https://github.com/Annex-Engineering/Sherpa_Mini-Extruder), dessin personnel |
| Capteur de palpage inductif | Tenstar Robot LJ12A3-4-Z/BX |
| Accéléromètre (input shaper) | BigTreeTech S2DW (LIS2DW) |
| Ventilateur de buse | Sunon MF50152VX-1L01C-S99 (1,95 W) |
| Ventilateur du radiateur | Sunon KDE2405PFB1-8 (1 W) |

## Historique de construction

### Les premiers essais

Avant la V1, j'ai commencé par un simple cadre CoreXY pour tester le concept. Ces tout premiers essais ont atteint 20 000 mm/s². Ce cadre fait partie intégrante du processus de conception : il m'a permis de me familiariser avec le CoreXY et d'imprimer mes premières pièces.

*\[Photo ou vidéo à ajouter : le premier cadre CoreXY.\]*

### La structure

J'ai construit un caisson fermé en contreplaqué. Le plateau repose sur un contreplaqué guidé par deux tiges filetées et deux tiges de maintien, une de chaque côté. Il peut s'incliner un peu à la main d'avant en arrière : c'est un défaut, pas une fonctionnalité.

La bobine est posée sur un tourniquet au-dessus de l'imprimante.

Quelques petites fissures sont apparues dans le contreplaqué. L'imprimante n'était pas terminée et a été transportée plusieurs fois, dont trois jours sur la banquette arrière d'une voiture. C'est seulement esthétique.

### L'électronique et les alimentations

J'ai choisi deux alimentations séparées : une pour le Raspberry Pi, l'autre pour les quatre moteurs et la carte de contrôle (drivers TMC2209).

Le plateau est branché directement sur le 230 V. Un relais statique (SSR) coupe ou rétablit son alimentation, et la carte ne lui envoie qu'un petit signal de commande. La puissance du plateau ne passe donc pas par l'alimentation 24 V, qui n'alimente que les moteurs et la carte.

Le Raspberry Pi est toujours allumé, puisqu'il a sa propre alimentation. Je peux m'y connecter à tout moment et lui demander, grâce à ses GPIO, d'allumer ou d'éteindre l'alimentation des moteurs et de la carte avec un SSR. Cela me permet de mettre l'imprimante sous tension ou hors tension quand je veux.

J'ai d'abord utilisé un Raspberry Pi 3, mais il tenait difficilement et je suis vite passé au Pi 4.

Une caméra est branchée sur le Pi. Je l'utilise pour faire des timelapse avec [Moonraker-Timelapse](https://github.com/mainsail-crew/moonraker-timelapse).

L'électronique est dans un compartiment séparé, en dessous du caisson, refroidi par des ventilateurs. J'ai branché le ventilateur de l'alimentation principale en 12 V au lieu de 24 V pour réduire le bruit. Une sonde de température a confirmé que le refroidissement n'en souffrait pas.

### Le plateau et le chauffage du caisson

Mon premier plan était un plateau 24 V adapté à l'Octopus (300 W max, 235 × 235 mm). La consommation, la vitesse de chauffe et la température maximale m'ont fait choisir un plateau de 300 × 300 mm en 230 V et 750 W, qui monte jusqu'à 180 °C. Les 6 mm d'épaisseur sont ceux de la plaque d'aluminium structurelle : la plaque chauffante est collée en dessous. Je l'ai choisie parce qu'elle est très rigide et qu'elle a pas mal d'inertie thermique. Elle est lourde, mais ce n'est pas un problème pour l'axe Z.

Le caisson monte à 60 °C sans ventilation et à 70 °C avec ventilation à fond. Il n'y a pas de porte sur cette version : pour le fermer, je pose des planches devant et dessus.

Le 230 V ajoute des contraintes de sécurité. Au début, le plateau n'était pas relié à la terre et il y avait de l'électricité statique. J'ai ajouté un disjoncteur différentiel dans l'imprimante par précaution, notamment pour les essais, mais il est redondant. Je vois aussi des oscillations sur la sonde de température du plateau, probablement parce que les câbles d'alimentation et de la sonde passent en parallèle. J'ai essayé de les torsader, sans effet. Ça n'affecte pas l'impression.

### Le logiciel

Je fais tourner Klipper. J'ai commencé avec Fluidd puis je suis passé à Mainsail : les deux se ressemblent, mais je préfère Mainsail. Je découpe les pièces avec OrcaSlicer et je partage la configuration que j'ai créée pour mon imprimante.

*\[Lien à ajouter : la configuration OrcaSlicer de l'imprimante.\]*

### La tête et le refroidissement

Le hotend vient du commerce et l'extrudeur est une variante du Sherpa Mini que j'ai dessinée moi-même.

Deux ventilateurs refroidissent la tête : le premier refroidit le filament à la sortie de la buse, le second refroidit le bloc de refroidissement.

### Le homing

J'ai d'abord utilisé des fins de course physiques, puis je suis passé au sensorless homing (StallGuard des TMC2209) pour simplifier le câblage et les pièces 3D. Le défaut, c'est qu'en cas de blocage de la buse, l'imprimante croit être à zéro.

### Les vibrations et le bruit

Le bruit vient surtout des vibrations des moteurs NEMA 17 : elles se propagent au caisson, qui joue la caisse de résonance. Au toucher, c'est la tige centrale du CoreXY qui vibre le plus, puis le caisson en bois. J'ai essayé plusieurs choses :

- au début, une pièce imprimée en PETG de 5 mm entre les moteurs et le contreplaqué, insuffisante pour isoler ;
- ensuite des silent blocs sous les moteurs, qui ont très bien marché, mais les vibrations passent alors par les courroies et augmentent avec leur tension ;
- des essais sur l'intensité d'alimentation des moteurs pour réduire les vibrations, avec un passage de 1,2 A à 1,0 A.

Les moteurs chauffent aussi beaucoup à 12 000 mm/s², ce qui m'a empêché d'aller plus haut : je n'ai jamais dépassé cette accélération sur la V1.

Le plateau faisait aussi un bruit aigu, surtout en haut de course et à la descente. Du WD-40 l'a réglé.

### La régulation de la buse

Une petite remarque : plusieurs calibrations PID n'ont pas supprimé une légère oscillation de -1 à +2,5 °C autour de la consigne. Sur un essai à 250 °C dans Mainsail, j'ai vu environ ±2 °C d'oscillation, jusqu'à 80 % de puissance à la montée et un dépassement à 252,5 °C. Cela n'a aucun effet sur l'impression.

### L'input shaper

Pour l'input shaper, j'utilise un accéléromètre qui m'aide à réduire le ghosting. Il est monté à l'envers, avec l'axe X du capteur tourné vers moi quand je suis devant l'imprimante. L'`axes_map` est réglé sur `-y, -x, -z`. Résultats actuels de `SHAPER_CALIBRATE` :

| Axe | Config actuelle |
| --- | --- |
| X | 2hump\_ei à 115,2 Hz |
| Y | mzv à 56 Hz |

*\[Images existantes à garder : `Pictures/shaper_calibrate_x.png` et `Pictures/shaper_calibrate_y.png`, côte à côte (49 % chacune).\]*

### Bilan

Ce qui marche : un caisson qui monte à 70 °C avec seulement les moteurs à l'intérieur, un plateau qui monte à 180 °C, une impression à 200 mm/s et deux matériaux imprimés (ABS, PETG).

Ce qui reste limité : les vibrations des moteurs qui passent dans le caisson, un plateau qui peut s'incliner, un homing sans capteur qui ne détecte pas un blocage de la buse et des moteurs qui chauffent à 12 000 mm/s².

*\[Image suggérée : un benchy ou une pièce imprimée sur la V1, pour illustrer le résultat.\]*
