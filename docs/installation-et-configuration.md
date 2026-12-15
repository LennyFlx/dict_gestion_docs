# Installation et configuration

Avant de pouvoir traiter vos premières déclarations avec DICT Gestion, quelques étapes d'installation et de configuration sont nécessaires.

Ce guide vous accompagne dans la préparation de votre environnement de travail afin que le plugin puisse exploiter vos données réseau et générer vos documents de réponse.

## Prérequis

Avant de commencer, assurez-vous de disposer des éléments suivants :

- Une version de QGIS comprise entre **3.44 et 4.xx**.
- Un projet QGIS contenant les couches de vos réseaux.
- Les gabarits de mise en page nécessaires à la production de vos plans.
- Un dossier disposant des droits d'écriture pour enregistrer vos documents.
- Un fichier XML de déclaration pour tester le fonctionnement du plugin.

## Installer et activer l'extension

Si vous disposez d'une archive d'installation de DICT Gestion :

1. Dans QGIS, ouvrez le menu **Extensions** → **Installer/Gérer les extensions**.
2. Sélectionnez **Installer depuis un ZIP**.
3. Sélectionnez l'archive d'installation du plugin.
4. Lancez l'installation.

Si DICT Gestion est déjà installé, assurez-vous simplement que l'extension est activée dans la liste des extensions installées.

Une fois le gestionnaire fermé, vous retrouverez la barre d'outils **DICT Gestion** dans votre interface QGIS.

![Barre d'outils DICT Gestion](assets/images/barre_outils.png)

## Configurer DICT Gestion

Depuis la barre d'outils, cliquez sur **Configuration de DICT Gestion**   
![Outil de configuration de DICT Gestion](assets/images/barre_outil_deroulant.png).

La fenêtre de configuration vous permet d'adapter le fonctionnement du plugin à votre environnement de travail et à vos besoins métier.

### Renseigner les emplacements des dossiers

Dans l'onglet **Chemin**, vous pouvez définir les différents emplacements utilisés par le plugin.

Dans la section **Dossiers principaux**, renseignez les champs suivants :

| Champ | Description |
|---|---|
| **Dossier de sortie des exports** | Emplacement dans lequel seront enregistrés vos dossiers de réponse finalisés. |
| **Importation des fichiers XML** | Emplacement proposé à l'ouverture de l'explorateur de fichiers lors du chargement d'une déclaration. |

![Exemple de configuration des chemins](assets/images/exemple_chemin_config.png)

Par défaut, l'explorateur de fichiers s'ouvre dans votre dossier *Documents*. Vous pouvez personnaliser cet emplacement afin d'accéder plus rapidement à vos déclarations.

<!--
Capture à réaliser : onglet Chemin de la fenêtre de configuration.
Afficher les dossiers principaux et les ressources avec des chemins fictifs.
Fichier attendu : assets/images/configuration-chemin.png
-->

### Renseigner les coordonnées de l'exploitant

Dans l'onglet **Récépissé**, vous pouvez renseigner les informations qui seront utilisées pour préremplir vos récépissés.

Complétez les informations relatives aux éléments suivants :

- **Exploitant**
- **Dommages aux ouvrages**
- **Responsable du dossier**

Cette configuration vous évite de ressaisir les mêmes informations lors du traitement de chaque déclaration.

### Associer les couches réseau

Pour identifier les réseaux concernés par une déclaration, DICT Gestion doit connaître les couches de votre projet QGIS qu'il doit analyser.

L'onglet **Réseaux** permet d'associer une ou plusieurs couches à un type de réseau.

#### Ajouter un réseau

1. Cliquez sur **+ Ajouter un réseau**.
2. Sélectionnez le **Type de réseau à ajouter**.
3. Cliquez sur **Ajouter**.

#### Associer les couches du projet

1. Dépliez le type de réseau précédemment ajouté.
2. Dans **Ajouter une couche du projet**, sélectionnez la couche souhaitée.
3. Cliquez sur **Ajouter**.
4. Répétez l'opération pour chaque couche à associer.

![Exemple de configuration des réseaux](assets/images/exemple_reseaux_config.png)

> **Important :** veillez à associer l'ensemble des couches correspondant au type de réseau configuré. Une configuration incomplète peut entraîner la non-détection de certains ouvrages lors de l'analyse d'une déclaration.

#### Modifier ou supprimer une association

Vous pouvez modifier votre configuration à tout moment :

- **Retirer** : retire l'association entre la couche et le type de réseau.
- **Supprimer ce réseau** : supprime la configuration du type de réseau ainsi que l'ensemble de ses associations.


### Configurer les gabarits et l'échelle des plans

Les gabarits permettent de définir la présentation des documents cartographiques générés par DICT Gestion.

Ils constituent la base de vos plans de réponse et permettent de conserver une présentation homogène d'un dossier à l'autre.

#### Définir l'emplacement des gabarits

Dans l'onglet **Chemin**, accédez à la section **Ressources**, puis renseignez le champ **Gabarits** avec l'emplacement contenant vos gabarits de mise en page.

> **Important :** pour qu'un gabarit soit reconnu par DICT Gestion, sa carte principale doit avoir pour identifiant `Carte`.

#### Choisir les gabarits par défaut

Dans l'onglet **Export des plans**, accédez à la section **Gabarits par défaut**.

Vous pouvez sélectionner un gabarit pour chacun des documents suivants :

- **Folios** : les plans détaillés des zones de travaux.
- **Plan d'ensemble** : le plan offrant une vue globale de l'emprise des travaux.

Les listes déroulantes affichent les gabarits disponibles dans l'emplacement précédemment configuré.

Les gabarits sélectionnés seront automatiquement utilisés lors du chargement d'une déclaration. Vous pourrez néanmoins les modifier au cours du traitement de votre dossier.

#### Définir l'échelle des folios

Dans la section **Échelle des folios**, sélectionnez l'échelle souhaitée pour vos plans :

- 1:200
- 1:500
- 1:1000

## Enregistrer votre configuration

Votre configuration minimale est maintenant terminée.

1. Cliquez sur **Enregistrer** dans la fenêtre de configuration.
2. Enregistrez votre projet QGIS afin de conserver les associations de couches réseau.

## Aller plus loin

DICT Gestion propose également des fonctionnalités complémentaires que vous pouvez configurer selon vos besoins :

- [Configurer l'enregistrement des déclarations en base de données](sauvegarde-des-declarations.md)
- [Configurer l'envoi des réponses par courriel](envoi-par-email.md)

Ces configurations sont facultatives et peuvent être réalisées ultérieurement.

---

**Vous êtes prêt à utiliser DICT Gestion !**

Poursuivez votre prise en main du plugin en découvrant son interface et ses différents outils.

**Étape suivante** · [Découvrir l'interface](decouverte-de-l-interface.md)