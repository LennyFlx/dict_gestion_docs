# Détection des réseaux et génération des folios

Lors du chargement d'une déclaration, DICT Gestion réalise automatiquement une série de traitements géographiques afin d'identifier les réseaux concernés par les travaux et de préparer les plans de réponse.

Ces traitements s'appuient sur les informations de la déclaration, les données réseau de votre projet QGIS et les paramètres du plugin.

Ce chapitre vous permet de comprendre comment DICT Gestion identifie les réseaux concernés, détermine les zones à représenter et construit les folios nécessaires à la production de vos plans.

## Détection des réseaux

### L'emprise des travaux

Le point de départ de l'analyse est l'emprise des travaux contenue dans le fichier XML de la déclaration.

Cette emprise représente la zone géographique déclarée par le demandeur. Lors du chargement du fichier, DICT Gestion récupère son contour et le représente directement sur la carte QGIS.

Avant de lancer l'analyse, le plugin prépare les données géographiques :

- Il répare les éventuelles géométries invalides de l'emprise.
- Il récupère les couches réseau associées dans sa configuration.
- Il utilise un système de coordonnées commun, le Lambert-93 (EPSG:2154), permettant notamment de travailler avec des distances exprimées en mètres.

Ces opérations sont réalisées automatiquement et ne nécessitent aucune intervention de votre part.

![detection emprise](assets/images/detection-emprise.png)

<!--
Illustration : emprise des travaux et réseaux environnants.
Fichier attendu : assets/images/detection-emprise.png
-->

### La zone de recherche

Pour identifier les réseaux concernés, DICT Gestion ne se limite pas strictement au contour de l'emprise déclarée.

Le plugin applique une marge de 5 mètres autour de l'emprise des travaux afin de prendre également en compte les ouvrages situés à proximité immédiate.

Cette opération, appelée tampon dans QGIS, permet de construire une zone de recherche comprenant :

- L'intégralité de l'emprise des travaux.
- Une marge supplémentaire de 5 mètres autour de celle-ci.

![detection zone recherche](assets/images/detection-zone-recherche.png)

<!--
Illustration : emprise d'origine et zone tampon de 5 mètres.
Faire apparaître un réseau situé en dehors de l'emprise,
mais à l'intérieur de la zone de recherche.
Fichier attendu : assets/images/detection-zone-recherche.png
-->

Un réseau peut donc être détecté même s'il ne traverse pas directement l'emprise des travaux.

> **Note :** cette marge est uniquement utilisée pour les traitements du plugin. Le contour de l'emprise affichée dans votre projet QGIS reste inchangé.

### L'identification des réseaux

Une fois la zone de recherche définie, DICT Gestion analyse chacune des couches réseau associées dans sa configuration.

Le plugin recherche les ouvrages qui présentent une intersection avec cette zone.

Par exemple :

- Une canalisation traversant l'emprise des travaux est retenue.
- Une canalisation située en dehors de l'emprise, mais dans la marge de 5 mètres, est également retenue.
- Une canalisation entièrement située en dehors de la zone de recherche n'est pas retenue.

Cette opération repose sur l'algorithme **Extraire par localisation** de QGIS.

![detection intersection reseaux](assets/images/detection-intersection-reseaux.png)

<!--
Illustration : identification des réseaux.
Distinguer les réseaux retenus des réseaux situés hors de la zone de recherche.
Fichier attendu : assets/images/detection-intersection-reseaux.png
-->

### Le découpage des réseaux

Une canalisation peut traverser la zone de recherche tout en se prolongeant sur plusieurs centaines de mètres.

Lors de son identification, la canalisation est sélectionnée dans son intégralité. Cependant, il n'est pas nécessaire de représenter toute sa longueur pour répondre à la déclaration.

DICT Gestion réalise donc une seconde opération : le découpage.

Le plugin conserve uniquement les portions des réseaux situées à l'intérieur de la zone de recherche.

Ces portions serviront ensuite de référence pour déterminer les zones à couvrir par les folios.

<!--
Illustration : comparaison avant et après le découpage.
Montrer une canalisation traversant la zone de recherche,
puis uniquement la portion conservée pour le calcul des folios.
Fichier attendu : assets/images/detection-decoupage-reseaux.png
-->

> **Note :** ces traitements sont réalisés sur des données temporaires. Les couches réseau de votre projet QGIS ne sont pas modifiées.

### Le résultat de la détection

À l'issue de ces traitements, DICT Gestion dispose des portions de réseaux situées dans la zone de recherche.

Un type de réseau est considéré comme concerné lorsqu'au moins une de ses couches contient des ouvrages après découpage.

Deux situations sont alors possibles :

| Résultat | Comportement du plugin |
|---|---|
| Des réseaux sont concernés | DICT Gestion poursuit le traitement et génère les folios. |
| Aucun réseau n'est détecté | Le plugin arrête la génération des folios et affiche le message « Aucun réseau concerné. » dans le journal des actions. |

Vous pouvez consulter le **Journal des actions** pour prendre connaissance du résultat de l'analyse.

## Génération des folios

Lorsque des réseaux sont détectés, DICT Gestion détermine automatiquement les zones à représenter dans les plans de réponse.

L'objectif est de produire une couverture cartographique adaptée aux réseaux concernés, en tenant compte du gabarit de mise en page et de l'échelle d'impression sélectionnés.

### Déterminer la zone à couvrir

À partir des portions de réseaux obtenues précédemment, DICT Gestion calcule un rectangle englobant l'ensemble des géométries retenues.

Ce rectangle représente la zone globale à partir de laquelle la grille de folios sera construite.

![folios rectangle englobant](assets/images/folios-rectangle-englobant.png)

<!--
Illustration : portions de réseaux découpées et rectangle englobant.
Fichier attendu : assets/images/folios-rectangle-englobant.png
-->

> **Note :** le rectangle englobant est déterminé à partir des réseaux détectés, et non directement à partir de l'emprise des travaux.

Cela explique pourquoi la couverture des folios ne correspond pas nécessairement à l'intégralité de l'emprise déclarée.

### Déterminer les dimensions d'un folio

La taille d'un folio dépend de deux paramètres :

- Les dimensions du cadre de carte dans le gabarit des folios.
- L'échelle d'impression définie dans la configuration du plugin.

Le cadre de carte correspond à l'espace réservé à la représentation cartographique dans votre mise en page QGIS.


### Construire la grille de folios

Une fois les dimensions d'un folio déterminées, DICT Gestion calcule le nombre de lignes et de colonnes nécessaires pour couvrir le rectangle englobant les réseaux.

Prenons l'exemple suivant :

- Rectangle englobant les réseaux : 90 × 50 m.
- Dimensions d'un folio : 40 × 30 m.

Le plugin construit alors une grille de trois colonnes et deux lignes, soit six folios potentiels.

La grille est centrée sur le rectangle englobant afin de répartir équitablement les espaces supplémentaires de chaque côté.

![foios construction grille](assets/images/folios-contruction-grille.png)

À ce stade, la grille contient toutes les cases nécessaires pour couvrir la zone globale des réseaux détectés.

Cependant, certaines de ces cases peuvent ne contenir aucun ouvrage utile à la réponse.

### Sélectionner les folios utiles

Afin d'éviter la production de pages ne contenant aucun réseau détecté, DICT Gestion analyse chaque case de la grille.

Le plugin conserve uniquement les cases présentant une intersection avec au moins une des portions de réseaux obtenues lors du découpage.

Les autres cases sont écartées.

![folios filtrage grille](assets/images/folios-filtrage-grille.png)

Cette étape permet de limiter le nombre de pages générées et de concentrer les documents cartographiques sur les ouvrages concernés.

Une case peut donc être écartée même si elle couvre une partie de l'emprise des travaux.

### Numéroter les folios

Les folios retenus sont regroupés dans une couche temporaire appelée **Folios**, directement accessible dans votre projet QGIS.

Ils sont numérotés de gauche à droite et de haut en bas, sans tenir compte des cases précédemment écartées.

![folios resultat final](assets/images/folios-resultat-final.png)

## Les limites de la détection automatique

La détection des réseaux et la génération des folios permettent d'automatiser une grande partie de la préparation des plans de réponse.

Le résultat de ces traitements dépend toutefois de plusieurs éléments :

- L'exactitude de l'emprise déclarée.
- La qualité des données géographiques de votre projet.
- Les couches réseau associées dans la configuration du plugin.
- Le gabarit de mise en page et l'échelle sélectionnés.

Une absence de réseau détecté ne garantit pas, à elle seule, l'absence réelle d'ouvrage dans la zone des travaux.

De la même manière, la génération automatique des folios constitue une première proposition de couverture cartographique, qu'il appartient à l'utilisateur de vérifier et d'ajuster si nécessaire.

DICT Gestion met à votre disposition des outils d'ajout et de retrait de folios permettant d'adapter cette couverture avant l'export.

Pour découvrir leur fonctionnement, consultez le chapitre [Folios et export des plans](folios-et-export-des-plans.md).