<div align="right">
  <a href="README.md">
    <img src="https://img.shields.io/badge/EN-English-C74646?style=for-the-badge" alt="English">
  </a>
  <a href="README_FR.md">
    <img src="https://img.shields.io/badge/FR-Français-2563A6?style=for-the-badge" alt="Français">
  </a>
</div>

# /!\ En progrès

# Imprimante 3D CoreXY DIY

Une imprimante 3D CoreXY que j'ai conçue et construite moi-même pour imprimer à chaud. La V1, en contreplaqué, imprime déjà de l'ABS et du PETG. La V2, en profilé aluminium, est en préparation.

<p align="center">
  <img src="Pictures/20261201_165849.jpg" width="500" alt="Imprimante 3D CoreXY DIY – V1">
</p>

<p align="center">
  <video src="Video/timelapse_eds_PLA_2h11m.gcode_20261129_2033.mp4" width="500" controls></video>
</p>

**Chiffres clés de la V1**

| Caisson chauffé | Plateau | Vitesse d'impression | Accélération max | Matériaux |
| --- | --- | --- | --- | --- |
| **70 °C** | **180 °C** | **200 mm/s** | **12 000 mm/s²** | **ABS, PETG** |

## Le projet

Je voulais une imprimante qui imprime à chaud, dessinée et construite par mes soins, que je puisse faire évoluer. Je documente ici chaque version, avec ce qui a marché et ce qui n'a pas marché. L'imprimante tourne sous Klipper, avec un Raspberry Pi 4 et une carte BigTreeTech Octopus.

## Deux versions

### V1 : contreplaqué

Un caisson fermé en contreplaqué de 19 mm, avec un caisson chauffé et un plateau de 750 W en 230 V. C'est la version avec laquelle j'imprime aujourd'hui. Voir le détail : V1

*\[Image à ajouter : photo de l'intérieur du caisson (tête, moteurs, plateau).\]*

### V2 : profilé aluminium

Un cadre en profilé aluminium, des moteurs sortis du caisson chauffé et refroidis par des ventilateurs, un plateau sur trois axes et une filtration de l'air. Elle est en préparation. Voir le détail : V2

*\[Image à ajouter : rendu ou capture de la CAO de la V2 (vue d'ensemble).\]*

|  | V1 (actuelle) | V2 (en préparation) |
| --- | --- | --- |
| Structure | Contreplaqué 19 mm | Profilé aluminium |
| Parois | Contreplaqué | Polycarbonate et ACM |
| Moteurs CoreXY | Dans le caisson | Hors du caisson, dans les angles arrière |
| Axe Z | 2 tiges filetées | 3 moteurs avec tige filetée |
| Homing et palpage | Sensorless homing, capteur à induction | Fins de course physiques, buse au contact du plateau |
| Filtration | Non | Oui |
| Changement de buse | Non | Plusieurs buses à terme |

## Points techniques marquants

- **Un caisson chauffé à 70 °C où seuls les moteurs sont à l'intérieur.** L'électronique reste à part, dans un compartiment refroidi.
- **Un plateau 230 V de 750 W piloté par un relais statique.** Le Raspberry Pi, toujours allumé, peut allumer et éteindre toute l'imprimante à distance.
- **Un input shaper réglé avec un accéléromètre**, pour limiter le ghosting à haute vitesse.
- **Un classifieur d'échec d'impression** qui analyse la pièce pour estimer l'avancement et détecter un échec (voir plus bas).

*\[Images existantes à garder : `Pictures/shaper_calibrate_x.png` et `Pictures/shaper_calibrate_y.png`, côte à côte (49 % chacune).\]*

*\[Images suggérées : 1) un benchy imprimé, à côté de l'imprimante ; 2) une capture de l'interface Mainsail pendant une impression ; 3) un schéma simple de l'alimentation (5 V / 24 V / 230 V + SSR).\]*

## Pour aller plus loin

- V1 : le caisson en contreplaqué : caractéristiques, composants référencés et historique de construction.
- V2 : le profilé aluminium : même plan, pour la version en préparation.

## Projets complémentaires

- **Séchage de filament « en ligne »** (projet GitHub séparé, preuve de concept en cours) : l'air du ventilateur du radiateur, légèrement chauffé, est envoyé vers le tube PTFE du filament au lieu d'être évacué, puis l'air humide ressort par le filtre, s'il y en a un.
- **Classifieur d'avancement et d'échec d'impression** : un modèle PyTorch (transfer learning sur MobileNetV3) et un modèle YOLO séparé (AI\_Piece\_Locator) qui détecte la pièce et zoome dessus. Les images d'entraînement sont rangées chacune dans son dossier, avec un `label.json` qui donne sa classe.

*\[Image suggérée : un exemple de détection (une image avec la pièce encadrée par le modèle YOLO, et la classe prédite).\]*
