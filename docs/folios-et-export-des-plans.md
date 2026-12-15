# Folios et export des plans

Lorsqu'une déclaration concerne un ou plusieurs réseaux, DICT Gestion vous accompagne dans la production des documents cartographiques nécessaires à votre réponse.

Le plugin génère automatiquement les folios à partir de l'emprise des travaux. Vous restez toutefois libre d'adapter leur couverture et la présentation de vos plans en fonction des besoins de chaque déclaration.

Ce chapitre vous présente les différents outils permettant de personnaliser, d'exporter et de vérifier vos documents cartographiques.

## Comprendre le fonctionnement des folios

Un folio représente une portion de la carte qui sera reproduite sur une page de votre plan détaillé.

Selon l'étendue de la zone de travaux, plusieurs folios peuvent être nécessaires pour représenter les réseaux à l'échelle souhaitée, tout en conservant une bonne lisibilité.

Lors du chargement d'une déclaration, DICT Gestion génère automatiquement une grille de folios en tenant compte de la configuration du plugin.

Chaque folio est numéroté afin de faciliter son identification sur la carte et dans les documents exportés.

<!--
Capture à réaliser : vue cartographique d'une déclaration avec plusieurs folios.
Mettre en évidence l'emprise des travaux et les numéros des folios.
Fichier attendu : assets/images/comprendre-les-folios.png
-->

### Folios et plan d'ensemble

DICT Gestion distingue deux types de documents cartographiques complémentaires :

| Document | Rôle |
|---|---|
| **Plan détaillé (folios)** | Représente les réseaux à l'échelle de travail choisie, sur une ou plusieurs pages. |
| **Plan d'ensemble** | Offre une vue globale de la zone des travaux et permet de situer les différents folios. |

Le plan détaillé permet de consulter précisément les réseaux, tandis que le plan d'ensemble facilite le repérage des différentes pages.

<!--
Illustration à réaliser : comparaison entre un plan d'ensemble et une page du plan détaillé.
Utiliser les documents d'une même déclaration fictive.
Fichier attendu : assets/images/comparaison-folios-plan-ensemble.png
-->

## Personnaliser la mise en page

Avant d'ajuster vos folios, vérifiez les gabarits sélectionnés dans la section **Mise en page** du panneau DICT Gestion.

Vous pouvez choisir indépendamment le gabarit utilisé pour les **Folios** et celui utilisé pour le **Plan d'ensemble**.

Par défaut, le plugin utilise les gabarits définis lors de sa configuration. Vous pouvez toutefois les modifier pour répondre aux besoins de la déclaration en cours.

<!--
Capture à réaliser : section Mise en page du panneau DICT Gestion.
Fichier attendu : assets/images/selection-gabarits.png
-->

### Modifier le gabarit des folios

Le choix du gabarit a une incidence sur la grille de folios.

Lorsque vous sélectionnez un nouveau gabarit pour les folios, DICT Gestion régénère automatiquement la grille afin de l'adapter à la nouvelle mise en page.

Si vous avez déjà apporté des modifications manuelles aux folios, une confirmation vous sera demandée avant de remplacer vos ajustements.

> **Conseil :** choisissez vos gabarits de mise en page avant de commencer à ajuster manuellement les folios. Vous éviterez ainsi de devoir renouveler vos modifications.

Pour en savoir plus sur la configuration des gabarits, consultez le chapitre [Installation et configuration](installation-et-configuration.md).

## Ajuster la couverture des folios

La génération automatique des folios constitue une première base de travail.

Selon la configuration des réseaux et la nature des travaux, il peut être nécessaire d'étendre ou d'adapter cette couverture pour améliorer la lisibilité des plans.

DICT Gestion met à votre disposition deux outils permettant de modifier les folios directement depuis la carte QGIS.

> **Important :** avant d'utiliser ces outils, assurez-vous que le mode édition de la couche **Folios** est désactivé dans QGIS. Les modifications doivent être réalisées à l'aide des outils du plugin.

### Ajouter un folio

L'ajout d'un folio permet d'étendre la couverture cartographique, notamment lorsqu'une partie du réseau mérite d'être représentée sur les plans de réponse.

1. Dans le panneau DICT Gestion, cliquez sur **Ajouter un folio**.
2. Déplacez le pointeur de votre souris sur la carte.
3. Un aperçu vous permet de visualiser l'emplacement du folio avant son ajout.
4. Cliquez sur l'emplacement souhaité pour ajouter le folio.
5. Répétez l'opération si nécessaire.

DICT Gestion renumérote automatiquement les folios après chaque modification.

Pour quitter l'outil, appuyez sur la touche **Échap** ou effectuez un clic droit sur la carte.

<!--
Capture à réaliser : utilisation de l'outil Ajouter un folio.
Afficher les folios existants ainsi que l'aperçu du nouveau folio.
Fichier attendu : assets/images/outil-ajout-folio.png
-->

### Retirer un folio

Le retrait d'un folio permet de supprimer une page qui n'apporte pas d'information utile à votre réponse.

1. Dans le panneau DICT Gestion, cliquez sur **Retirer un folio**.
2. Déplacez le pointeur de votre souris sur la carte.
3. Cliquez sur le folio que vous souhaitez retirer.
4. Répétez l'opération si nécessaire.

Les folios restants sont automatiquement renumérotés par le plugin.

Pour quitter l'outil, appuyez sur la touche **Échap** ou effectuez un clic droit sur la carte.

<!--
Capture à réaliser : utilisation de l'outil Retirer un folio.
Mettre en évidence le folio à retirer.
Fichier attendu : assets/images/outil-retrait-folio.png
-->

> **Attention :** veillez à conserver une couverture suffisante de la zone à représenter. Au moins un folio doit être présent pour permettre l'export des plans.

## Comprendre les formats d'export

DICT Gestion permet de produire des documents PDF ainsi que des fichiers cartographiques vectoriels complémentaires.

Les formats prévus pour la déclaration en cours sont indiqués dans l'infobulle du bouton **Exporter les plans**.

Pour consulter cette information, placez simplement le pointeur de votre souris sur le bouton.

<!--
Capture à réaliser : bouton Exporter les plans avec son infobulle visible.
Fichier attendu : assets/images/formats-export-plans.png
-->

### Export au format PDF

Les documents PDF constituent les principaux supports cartographiques de votre réponse.

DICT Gestion peut générer les documents suivants :

| Document | Nom du fichier |
|---|---|
| Plan détaillé | `plans_<numero-tele-service>.pdf` |
| Plan d'ensemble | Fichier PDF commençant par `pe_` |

Lorsque plusieurs folios sont présents, le plan d'ensemble permet de situer les différentes pages du plan détaillé.

### Export au format vectoriel

En complément des documents PDF, DICT Gestion peut produire des fichiers vectoriels.

Contrairement aux documents PDF destinés principalement à la consultation, les fichiers vectoriels permettent de réutiliser les données géographiques dans des logiciels de cartographie ou de dessin technique.

Deux formats sont disponibles :

| Format | Description |
|---|---|
| **DXF** | Format couramment utilisé dans les logiciels de dessin assisté par ordinateur (DAO). Dans DICT Gestion, cet export est réservé aux couches linéaires. |
| **Shapefile (Shape)** | Format de données géographiques couramment utilisé dans les logiciels SIG. Les différents fichiers qui le composent sont regroupés dans une archive ZIP. |

Le complément vectoriel s'appuie sur les couches réseau visibles autour de l'emprise des travaux.

Avant de lancer l'export, vérifiez donc que les couches réseau à prendre en compte sont correctement affichées dans votre projet QGIS.

## Exporter les plans

Une fois les folios ajustés et les gabarits sélectionnés, vous pouvez procéder à la génération des documents cartographiques.

### Avant de lancer l'export

Prenez le temps de vérifier les éléments suivants :

- La couverture des folios est adaptée à la zone des travaux.
- Les réseaux à représenter sont correctement affichés.
- Les gabarits de mise en page sélectionnés correspondent à vos besoins.
- Les formats d'export annoncés sont adaptés à la réponse attendue.

### Lancer la génération des documents

1. Cliquez sur **Exporter les plans**.
2. Suivez le déroulement des opérations dans le **Journal des actions**.
3. Attendez la fin de la génération des documents.

Une coche verte sous le bouton d'export vous indique que l'étape est terminée.

<!--
Capture à réaliser : export terminé dans le panneau DICT Gestion.
Afficher la coche verte et les messages du journal associés à l'export.
Fichier attendu : assets/images/traitement-export-termine.png
-->

> **Important :** attendez la fin de l'export avant de charger une nouvelle déclaration ou de fermer votre projet QGIS.

Si une difficulté survient pendant la génération des documents, consultez les messages affichés dans le journal afin d'identifier son origine.

## Vérifier les documents générés

La génération automatique des plans permet de gagner du temps dans le traitement des déclarations. Une vérification des documents produits reste toutefois nécessaire avant de préparer votre réponse.

Vous pouvez ouvrir les documents PDF directement depuis les liens présents dans le **Journal des actions**.

### Vérifier le plan détaillé

Lors de la consultation du document, assurez-vous notamment que :

- La zone des travaux est correctement représentée.
- Les réseaux concernés sont visibles et lisibles.
- La couverture des différentes pages est suffisante.
- Les informations présentes dans la mise en page sont correctes.
- Aucun élément important n'est absent ou illisible.

### Vérifier le plan d'ensemble

Lorsque plusieurs folios sont présents, vérifiez également le plan d'ensemble.

Assurez-vous que la localisation des différents folios est compréhensible et que le document offre une vision globale de la zone des travaux.

Si le plan d'ensemble n'a pas été généré correctement, consultez le **Journal des actions**.

### Vérifier les fichiers vectoriels

Si un export vectoriel était annoncé, accédez au dossier de sortie de la déclaration afin de vérifier la présence des fichiers correspondants.

L'ensemble des documents produits est enregistré dans le dossier associé à la déclaration en cours.

## Modifier les plans après un export

Il est possible que vous identifiiez une modification à apporter après avoir consulté les documents générés.

Vous pouvez revenir sur la carte, ajuster les folios ou sélectionner un autre gabarit de mise en page.

Une fois vos modifications effectuées :

1. Exportez de nouveau les plans.
2. Vérifiez les nouveaux documents générés.
3. Régénérez le récépissé avant de procéder à la finalisation du dossier.

Cette démarche permet de conserver une cohérence entre les documents cartographiques et le récépissé qui accompagneront votre réponse.

---

Vos documents cartographiques sont maintenant prêts à accompagner votre réponse.

Vous pouvez poursuivre le traitement de votre déclaration en préparant le récépissé.


