## Mathis Borie

Élève ingénieur à l'École des Ponts et Chaussées dans le parcours de mathématiques et d'informatique, vision apprentissage.

## Mes projets principaux
Je pratique le kayak de rivière, et m'intéresse donc beaucoup aux débits des rivières.

### 1. Castalia Flow

Projet semi-professionnel (API pour usage professionnel disponible)

<a href="https://castaliaflow.com"><img src="animations/logo_castalia.png" alt="Castalia Flow" height="40" align="left"></a>

**Le débit des rivières françaises sur 1 524 stations, prévision sur 5 jours, 300 scénarios par station hydraulique.**
Nouvelle prévision 4 fois par jour, sur [castaliaflow.com](https://castaliaflow.com). Présentation et résultats : [`castalia-flow`](https://github.com/MathisBorie/castalia-flow).

<br clear="left">

<a href="https://castaliaflow.com"><img src="animations/castalia.webp" alt="Castalia Flow : la carte des débits prévus, une prévision avec ses 300 scénarios et ses intervalles, les notes de qualité" width="640"></a>

### 2. Réduction de modèle pour l'écoulement de Darcy

Projet de recherche

**Un modèle hyper-réduit (POD + EIM) 80 fois plus rapide que les éléments finis, pour une erreur du même ordre de grandeur.**
Projet de 1re année aux Ponts, à quatre : [`reduction-hyperreduction-darcy`](https://github.com/MathisBorie/reduction-hyperreduction-darcy).

<a href="https://github.com/MathisBorie/reduction-hyperreduction-darcy"><img src="animations/darcy.webp" alt="En haut, la conductivité et la pression du calcul complet (1,73 s) ; en bas, la conductivité reconstruite par l'EIM avec de plus en plus de modes et la pression du modèle hyper-réduit (environ 0,02 s)" width="640"></a>

### 3. Le niveau de la Romanche par vision

Projet personnel pour fournir à la communauté des sports d’eau vive l’information sur les niveaux de la Romanche

**Mesurer en direct le niveau d'eau de la Romanche à partir des photos d'une caméra : 3 modèles (DINOv2, SAM), environ 5 cm d'erreur médiane.**
Les modèles sont publiés dans [`vision_romanche_level`](https://github.com/MathisBorie/vision_romanche_level) et utilisés sur le site de Simon : [romanche.simon-duchene.workers.dev](https://romanche.simon-duchene.workers.dev).

<a href="https://github.com/MathisBorie/vision_romanche_level"><img src="animations/romanche.webp" alt="Cinq photos de la Romanche (eau haute ou basse, jour ou nuit) : DINOv2 découpe chaque photo en petits carrés, sépare l'eau de la berge et trace le niveau" width="640"></a>

## Autres projets

| Projet | Résumé |
|---|---|
| [`AlphaZero_Gardner_MCTS_parameters`](https://github.com/MathisBorie/AlphaZero_Gardner_MCTS_parameters) | AlphaZero sur les échecs miniatures 5×5 de Gardner (à venir) |
| [River Lab](https://mathisborie.github.io/river_level/) | Mon premier projet de prévision : entraîner soi-même son modèle dans le navigateur (devenu inintéressant à utiliser depuis la sortie de [castaliaflow.com](https://castaliaflow.com)) |

## Contact

[castaliaflow.com](https://castaliaflow.com) · [mathis.borie@castaliaflow.com](mailto:mathis.borie@castaliaflow.com)
