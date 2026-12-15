# Export StaR-DT (Beta)

DICT Gestion permet de transmettre les données vectorielles de vos réseaux au format **StaR-DT**, en complément des documents de réponse habituels.

Cette fonctionnalité est facultative et nécessite une configuration préalable. Une fois configurée, la génération du fichier StaR-DT s'effectue automatiquement lors de la finalisation d'un dossier lorsque le déclarant souhaite recevoir ce format.



> **ATTENTION : Fonctionnalité en version bêta**
>
> L'export StaR-DT est actuellement proposé en version bêta. Bien que la fonctionnalité soit opérationnelle et que les fichiers générés fassent l'objet d'une validation technique, certaines possibilités offertes par le standard ne sont pas encore prises en charge. Cette phase bêta permet de confronter la fonctionnalité à différents environnements de travail, structures de données et cas d'utilisation réels. Il est donc recommandé de vérifier le contenu des fichiers générés avant leur transmission au déclarant. Les retours d'expérience, signalements d'anomalies et suggestions d'amélioration sont les bienvenus afin de faire évoluer cette fonctionnalité et d'en améliorer la fiabilité.

## Comprendre le StaR-DT

Le StaR-DT (Standard Réseaux pour les Déclarations de Travaux) est un standard d'échange de données géographiques élaboré par le Conseil national de l'information géolocalisée (CNIG).

Il permet aux exploitants de transmettre une représentation numérique de leurs ouvrages dans un format commun. Le déclarant peut ainsi exploiter les données de plusieurs exploitants au sein d'un même logiciel cartographique, sans avoir à redessiner les réseaux à partir des plans PDF reçus.


Contrairement à un plan PDF, un fichier StaR-DT contient des géométries ainsi que des informations associées aux ouvrages, comme leur état de fonctionnement, leur classe de précision, leur matériau ou encore leurs dimensions.

DICT Gestion permet de générer des fichiers au format StaR-DT v1.0, dans la limite des classes, géométries et propriétés prises en charge par le plugin.

## Activer la fonctionnalité

Dans la barre d'outils, ouvrez **Configuration de DICT Gestion**, puis sélectionnez l'onglet **StaR-DT**.

Activez la fonctionnalité pour permettre la génération des fichiers StaR-DT lors du traitement des déclarations.

La configuration se décompose en deux parties :

- **Réseaux de rattachement** : définition des réseaux auxquels appartiennent vos ouvrages.
- **Mappings** : association des couches de votre projet QGIS aux classes et propriétés du standard StaR-DT.

![configuration stardt](assets/images/configuration-stardt.png)

## Configurer les réseaux de rattachement

Avant de configurer vos couches, vous devez définir les réseaux auxquels appartiennent les ouvrages que vous souhaitez exporter.

Un réseau de rattachement représente un ensemble d'ouvrages appartenant à un même réseau. Plusieurs couches QGIS peuvent être associées à un seul réseau de rattachement.

Par exemple, les couches de canalisations, de vannes et de branchements d'eau potable peuvent être associées au même réseau AEP.

### Ajouter un réseau

Dans la section **Réseaux de rattachement**, ajoutez un réseau et renseignez les informations suivantes :

| Information | Description |
| --- | --- |
| **Nom** | Nom permettant d'identifier le réseau. |
| **Thème** | Nature du réseau selon la nomenclature StaR-DT. |
| **Responsable** | Nom de l'organisme responsable du réseau. |
| **Mention** | Mention associée aux données transmises, notamment concernant leur utilisation. |

Validez la création du réseau, puis répétez l'opération pour les autres réseaux que vous souhaitez prendre en charge.

![stardt creation reseau](assets/images/stardt-creation-reseau.png)

## Configurer le mapping d'une couche

Les données de votre projet QGIS ne suivent pas nécessairement la structure du standard StaR-DT. Le mapping permet d'établir une correspondance entre vos données métier et les informations attendues par le standard.

Cette configuration est réalisée pour chaque couche que vous souhaitez exporter. Elle ne modifie ni la structure ni le contenu de vos couches sources.

### Associer une couche à une classe StaR-DT

Dans la section dédiée aux mappings, ajoutez une nouvelle configuration.

1. Dans **Couche QGIS**, sélectionnez la couche contenant les ouvrages à exporter.
2. Dans **Classe StaR-DT**, sélectionnez la classe correspondant à la nature des ouvrages.
3. Dans **Réseau**, sélectionnez le réseau de rattachement précédemment configuré.

Les classes proposées dépendent du type de géométrie de la couche sélectionnée.

Une classe StaR-DT définit un type d'ouvrage ainsi que les propriétés permettant de le décrire.

Voici quelques exemples d'associations possibles :

| Couche QGIS | Classe StaR-DT |
| --- | --- |
| Canalisations d'eau potable | `CanalisationEau` |
| Collecteurs d'assainissement | `CanalisationAssainissementPluviale` |
| Regards visitables | `RegardVisitable` |
| Accessoires de réseau | `Accessoire` |

Ces associations sont données à titre d'exemple. Sélectionnez la classe correspondant à la nature réelle des ouvrages de votre couche.

![stardt configuration mapping](assets/images/stardt-configuration-mapping.png)

### Comprendre le tableau des attributs

Une fois la classe sélectionnée, le tableau affiche les propriétés StaR-DT qui lui sont associées.

Les propriétés sont présentées dans un ordre permettant de configurer en priorité les informations les plus importantes.

- **Attributs automatiques** : le réseau de rattachement et la géométrie sont renseignés automatiquement par le plugin.
- **Attributs obligatoires** : identifiés par un astérisque (*), ils doivent être renseignés pour respecter la structure attendue par le standard.
- **Attributs recommandés** : affichés en bleu, ils permettent d'améliorer la qualité et la complétude des données transmises.
- **Attributs facultatifs** : ils peuvent être renseignés selon les informations disponibles dans votre couche.
- **Attributs non pris en charge** : affichés en gris en fin de tableau, ils ne peuvent pas être configurés dans la version actuelle du plugin.

La case **Afficher uniquement les attributs obligatoires** permet de limiter l'affichage aux propriétés obligatoires.

> ATTENTION : Les attributs recommandés par DICT Gestion ne constituent pas une liste exhaustive des informations nécessaires à une réponse DT/DICT. Il appartient à l'exploitant de transmettre les informations requises et de vérifier leur exactitude.

### Associer les attributs

Pour chaque attribut configurable, la colonne **Mode** permet de choisir la manière dont la valeur sera renseignée lors de l'export.

| Mode | Fonctionnement |
| --- | --- |
| **Ignorer** | L'attribut n'est pas renseigné dans le fichier StaR-DT. |
| **Champ source** | La valeur est récupérée depuis un champ de la couche QGIS. |
| **Valeur fixe** | Une même valeur est utilisée pour tous les ouvrages de la couche. |
| **Expression QGIS** | La valeur est calculée à partir d'une expression QGIS. |

Le contenu de la colonne **Valeur / Source** s'adapte automatiquement au mode sélectionné.

#### Utiliser un champ source

Sélectionnez le mode **Champ source**, puis choisissez dans la liste déroulante le champ de votre couche contenant l'information attendue.

Par exemple, pour renseigner l'attribut StaR-DT `identifiant`, sélectionnez le champ contenant l'identifiant métier de vos ouvrages.

#### Utiliser une valeur fixe

Sélectionnez le mode **Valeur fixe**, puis renseignez ou sélectionnez la valeur à utiliser.

Ce mode est particulièrement utile lorsqu'une information est commune à l'ensemble des ouvrages d'une couche.

Par exemple, si toutes les canalisations d'une couche fonctionnent sous pression, vous pouvez renseigner une valeur fixe pour l'attribut `ecoulement`.

#### Utiliser une expression QGIS

Sélectionnez le mode **Expression QGIS**, puis renseignez une expression permettant de calculer la valeur attendue.

Vous pouvez notamment utiliser une expression pour combiner plusieurs champs, convertir une valeur ou appliquer une condition.

L'éditeur d'expressions de QGIS est accessible directement depuis le tableau.

#### Renseigner une unité

Certaines propriétés StaR-DT correspondent à des mesures, comme les dimensions ou les profondeurs des ouvrages.

Pour ces propriétés, une liste déroulante est disponible dans la colonne **Unité**.

Sélectionnez l'unité correspondant à la valeur renseignée.

Par exemple, si le champ contenant le diamètre de vos canalisations est exprimé en millimètres, sélectionnez l'unité correspondante.

> ATTENTION : L'unité sélectionnée doit correspondre à celle de vos données sources. Le choix d'une unité ne convertit pas automatiquement la valeur d'origine.

<!--
Capture du tableau des attributs avec les différents modes de mapping utilisés.
Présenter un champ source, une valeur fixe, une expression QGIS et une dimension avec son unité.
Fichier attendu : assets/images/stardt-modes-mapping.png
-->

## Configurer les correspondances des valeurs

Certaines propriétés StaR-DT utilisent une liste de valeurs prédéfinies, appelée nomenclature.

Les valeurs présentes dans vos données métier peuvent différer de celles attendues par le standard.

Par exemple, votre couche peut utiliser la valeur `en service` pour décrire l'état d'une canalisation, alors que le StaR-DT attend le code `functional`.

La configuration des correspondances permet d'effectuer cette conversion automatiquement lors de l'export.

### Associer les valeurs métier aux valeurs StaR-DT

Pour une propriété utilisant une nomenclature :

1. Sélectionnez le mode **Champ source**, puis le champ contenant vos données métier.
2. Dans la colonne **Correspondances**, cliquez sur **Configurer**.
3. Cliquez sur **Charger les valeurs distinctes** pour récupérer les différentes valeurs présentes dans le champ sélectionné.
4. Pour chaque valeur métier, sélectionnez la valeur StaR-DT correspondante.
5. Cliquez sur **OK** pour valider les correspondances.

Voici un exemple de correspondances pour l'attribut `statut` :

| Valeur métier | Valeur StaR-DT |
| --- | --- |
| en service | `functional` |
| abandonné définitivement | `decommissioned` |

Les correspondances doivent être adaptées à la signification réelle des valeurs utilisées dans vos données.

Vous pouvez également utiliser **Ajouter manuellement** pour renseigner une valeur métier qui n'est pas encore présente dans votre couche.

Dans le cas d'une expression QGIS, les correspondances sont renseignées manuellement à partir des valeurs susceptibles d'être retournées par l'expression.

Lorsque des correspondances sont enregistrées, leur nombre apparaît sur le bouton **Configurer**.

![stardt correspondance valeurs](assets/images/stardt-correspondance-valeurs.png)

> ATTENTION : Si vos données contiennent une valeur métier qui ne possède pas de correspondance valide, la génération du fichier StaR-DT peut échouer. Pensez à actualiser vos correspondances lorsque de nouvelles valeurs apparaissent dans vos couches.

## Choisir les attributs à renseigner

En complément des attributs obligatoires, il est fortement conseillé de renseigner les informations utiles au déclarant, lorsqu'elles sont disponibles dans vos données.

Pour une couche de canalisations, vous pouvez notamment privilégier les propriétés suivantes :

| Attribut | Information |
| --- | --- |
| `precisionXY` | Classe de précision planimétrique de l'ouvrage. |
| `precisionZ` | Classe de précision altimétrique de l'ouvrage. |
| `dimension` | Diamètre ou dimension de l'ouvrage, selon sa nature. |
| `materiau` | Matériau constitutif de l'ouvrage. |
| `identifiant` | Identifiant métier de l'ouvrage. |
| `sensible` | Caractère sensible du réseau. |
| `miseAJour` | Date de mise à jour des informations de l'ouvrage. |

Les propriétés disponibles dépendent de la classe StaR-DT sélectionnée.

Ne renseignez pas de valeurs approximatives dans le seul but de compléter un attribut. Les informations transmises doivent correspondre aux données dont vous disposez.

## Tester le mapping

Avant d'enregistrer votre configuration, vous pouvez vérifier son fonctionnement directement depuis la fenêtre de mapping.

1. Cliquez sur **Tester le mapping**.
2. Définissez le nombre d'entités à tester.
3. Cliquez sur **Lancer le test**.
4. Consultez les résultats du diagnostic.

Le diagnostic applique la configuration aux entités testées et vérifie notamment les valeurs obtenues, les correspondances, les géométries ainsi que la validité du fichier GML produit pour les entités traitées avec succès.

En cas d'erreur, le tableau indique l'identifiant de l'entité concernée et la cause du problème.

Le bouton **Copier le rapport** permet de récupérer le résultat du diagnostic afin de faciliter l'analyse des erreurs.

![stardt diagnostic](assets/images/stardt-diagnostic.png)

> ATTENTION : Un diagnostic réussi garantit uniquement que les entités testées ont passé les contrôles effectués. Il ne garantit pas que toutes les entités de votre couche pourront être exportées ni que les informations transmises sont exactes.

Corrigez les éventuelles erreurs, puis relancez le diagnostic avant de valider votre mapping.

## Enregistrer la configuration

Une fois le mapping terminé, cliquez sur **OK** pour le valider.

Répétez l'opération pour toutes les couches que vous souhaitez prendre en compte lors de la génération des fichiers StaR-DT.

Lorsque la configuration est terminée, cliquez sur **Enregistrer** dans la fenêtre de configuration de DICT Gestion.

> ATTENTION : La configuration StaR-DT est enregistrée dans le projet QGIS. **Pensez à enregistrer votre projet QGIS pour conserver les réseaux de rattachement et les mappings configurés**.

Chaque projet QGIS peut ainsi disposer de sa propre configuration StaR-DT.

## Traiter une déclaration demandant le StaR-DT

Une fois la configuration terminée, aucune manipulation supplémentaire n'est nécessaire pour déclencher la génération du fichier.

Lors du chargement d'une déclaration, DICT Gestion analyse les souhaits du déclarant.

Si le format StaR-DT est demandé, celui-ci apparaît dans le champ **Format vectoriel** de la section **Souhaits du déclarant**.

<!--
Capture de la section Souhaits du déclarant dans le panneau principal de DICT Gestion.
Afficher StaR-DT dans le champ Format vectoriel.
Fichier attendu : assets/images/stardt-souhait-declarant.png
-->

Poursuivez ensuite le [traitement de la déclaration](traitement-declaration.md) normalement.

### Génération du fichier StaR-DT

Lorsque vous finalisez le dossier, DICT Gestion génère automatiquement le fichier StaR-DT si les deux conditions suivantes sont réunies :

- Le déclarant souhaite recevoir le format StaR-DT.
- La fonctionnalité StaR-DT est activée dans la configuration du plugin.

Le plugin recherche les ouvrages concernés dans les couches disposant d'un mapping, applique les correspondances configurées, puis génère et valide le fichier GML.

Plusieurs couches et réseaux de rattachement peuvent être regroupés dans un même fichier.

Consultez le **Journal des actions** pour vérifier le résultat de la génération et connaître le nombre d'ouvrages exportés.

<!--
Capture du Journal des actions après la finalisation d'un dossier demandant le StaR-DT.
Mettre en évidence le message confirmant la génération du fichier ainsi que le nombre d'ouvrages exportés.
Fichier attendu : assets/images/stardt-finalisation.png
-->

### En cas d'échec de la génération

Si le fichier StaR-DT ne peut pas être généré, un avertissement indique la cause du problème et peut vous proposer de poursuivre la finalisation sans fichier StaR-DT.

Il est conseillé d'annuler la finalisation, de corriger les erreurs indiquées, puis de relancer le traitement.

> ATTENTION : Poursuivre la finalisation sans fichier StaR-DT ne dispense pas l'exploitant de ses obligations concernant la réponse à apporter au déclarant.

## Retrouver le fichier généré

Le fichier `StaR-DT.gml` est disponible dans le dossier de réponse, aux côtés des plans, du récépissé et des éventuelles annexes.

Lorsqu'il est généré avec succès, le fichier est pris en compte dans le calcul du nombre de pièces jointes du récépissé.

Si vous utilisez la fonctionnalité d'[envoi par mail](envoi-par-email.md) de DICT Gestion, le fichier StaR-DT validé lors de la finalisation est également ajouté aux fichiers de réponse à transmettre.

Vérifiez les fichiers présents avant de transmettre votre réponse au déclarant.

## Visualiser un fichier StaR-DT dans QGIS

Vous pouvez ouvrir le fichier GML généré directement dans QGIS afin de vérifier les ouvrages exportés.

1. Glissez le fichier `StaR-DT.gml` dans QGIS.
2. Sélectionnez les couches que vous souhaitez importer si une fenêtre de sélection apparaît.
3. Vérifiez le positionnement des ouvrages sur la carte.
4. Ouvrez la table attributaire des couches pour consulter les informations disponibles.

Selon la configuration de QGIS, certains attributs StaR-DT utilisant des références peuvent ne pas être visibles dans la table attributaire.

Pour les afficher, ouvrez **Préférences** → **Options** → **Système**, puis activez les variables d'environnement personnalisées et ajoutez la variable suivante :

| Variable | Valeur |
| --- | --- |
| `GML_ATTRIBUTES_TO_OGR_FIELDS` | `YES` |

Redémarrez QGIS, puis importez de nouveau le fichier GML. Si un fichier `.gfs` a été généré à côté du GML lors d'une précédente importation, retirez les couches concernées et supprimez ce fichier avant de procéder à la nouvelle importation.

Certains attributs apparaissent alors avec le suffixe `_href`. Ces champs contiennent des références vers des valeurs du standard ou vers d'autres objets du fichier GML.

<!--
Capture de QGIS après l'importation d'un fichier StaR-DT.
Afficher les ouvrages sur la carte, les différentes couches importées ainsi que la table attributaire d'une couche.
Fichier attendu : assets/images/stardt-visualisation-qgis.png
-->

## Limites de la fonctionnalité

La fonctionnalité StaR-DT de DICT Gestion ne prend pas en charge l'intégralité des possibilités offertes par le standard.

La version actuelle permet notamment :

- L'export des géométries ponctuelles et linéaires en deux dimensions.
- L'export de plusieurs couches et réseaux dans un même fichier.
- La configuration des attributs à partir de champs sources, de valeurs fixes ou d'expressions QGIS.
- La conversion des valeurs métier vers les nomenclatures StaR-DT.
- La validation du fichier GML avant son intégration au dossier de réponse.

Certaines géométries complexes, les géométries comportant plusieurs parties distinctes, les géométries en trois dimensions et certaines associations entre ouvrages ne sont pas prises en charge.

Les propriétés indisponibles sont identifiées directement dans la fenêtre de configuration du mapping.

La validation du fichier généré permet de vérifier sa conformité technique au schéma utilisé par DICT Gestion. Elle ne constitue pas une vérification de l'exactitude des données sources ni de la conformité réglementaire de l'ensemble de la réponse DT/DICT.