# Sauvegarde des déclarations

DICT Gestion propose une fonctionnalité de sauvegarde permettant de conserver les données des déclarations traitées directement dans votre environnement cartographique.

En complément des documents de réponse générés par le plugin, vous pouvez enregistrer l'emprise des travaux ainsi que les informations associées à chaque déclaration dans une couche dédiée.

Cette fonctionnalité permet notamment de :

- Visualiser les déclarations traitées sur votre territoire.
- Retrouver les informations associées à un dossier.
- Identifier les déclarations concernées par vos réseaux.
- Effectuer des recherches, des analyses et des traitements depuis QGIS.
- Partager les informations entre plusieurs utilisateurs lorsque la couche repose sur une source de données partagée.

La sauvegarde des déclarations est facultative et nécessite une configuration préalable.

## Activer la sauvegarde des déclarations

Ouvrez la fenêtre de configuration de DICT Gestion, puis accédez à l'onglet **Sauvegarde des déclarations**.

Cochez l'option **Activer la sauvegarde des déclarations** pour activer la fonctionnalité.

Vous disposez alors de deux possibilités :

- Utiliser une couche existante dans votre projet QGIS.
- Créer une nouvelle table PostgreSQL/PostGIS directement depuis le plugin.

## Utiliser une couche existante

Si vous disposez déjà d'une couche compatible, sélectionnez-la dans le projet QGIS pour y enregistrer vos déclarations.

### Caractéristiques de la couche

Pour permettre l'enregistrement des déclarations, la couche doit respecter les caractéristiques suivantes :

| Caractéristique | Valeur attendue |
|---|---|
| Type de couche | Vectorielle |
| Type de géométrie | MultiPolygon 2D |
| Système de coordonnées | RGF93 / Lambert-93 (EPSG:2154) |
| Structure attributaire | Champs attendus par DICT Gestion |
| Droits d'accès | Ajout et modification des entités, de leurs attributs et de leurs géométries |

La couche doit également être présente dans le projet QGIS, être valide, ne pas être en cours d'édition et ne pas comporter de filtre de sous-ensemble.

Le mode de transaction du projet QGIS doit être désactivé.

> **IMPORTANT :** La présence d'une couche dans le sélecteur ne garantit pas sa compatibilité avec DICT Gestion. Les contrôles nécessaires à l'enregistrement sont effectués lors de la finalisation du dossier.

### Sources de données

DICT Gestion s'appuie sur les mécanismes d'écriture de QGIS pour enregistrer les déclarations dans la couche sélectionnée.

L'utilisation d'une couche PostgreSQL/PostGIS est recommandée, notamment pour disposer d'un environnement de travail partagé entre plusieurs utilisateurs.

D'autres sources de données peuvent être sélectionnées, sous réserve qu'elles respectent les caractéristiques attendues et prennent en charge les données transmises par le plugin. Leur compatibilité n'est toutefois pas garantie.

Une fois votre couche sélectionnée, enregistrez votre configuration ainsi que votre projet QGIS.

## Créer une table PostGIS

Si vous ne disposez pas encore d'une couche adaptée, DICT Gestion vous permet de créer directement une table dans une base de données PostgreSQL/PostGIS.

Le plugin se charge de créer la structure géographique et attributaire nécessaire à la sauvegarde des déclarations. Vous n'avez donc pas besoin de créer manuellement les différents champs.

### Prérequis

Avant de créer votre table, assurez-vous de disposer :

- D'une connexion PostgreSQL configurée dans QGIS.
- D'une base de données disposant de l'extension PostGIS.
- Des droits nécessaires à la création d'une table dans le schéma souhaité.

### Création de la table

Depuis l'onglet **Sauvegarde des déclarations**, cliquez sur le bouton **Créer une table PostGIS…**.

Une nouvelle fenêtre vous permet de renseigner les informations nécessaires à sa création.

![interface configuration base](assets/images/interface-config-base.png)

| Paramètre | Description |
|---|---|
| Connexion PostgreSQL | Connexion à la base de données dans laquelle seront enregistrées les déclarations. |
| Schéma | Schéma dans lequel sera créée la table. |
| Nom de la table | Nom que vous souhaitez attribuer à votre table des déclarations. |

Par défaut, DICT Gestion propose le schéma `public`, lorsque celui-ci est disponible, ainsi que le nom de table `dossiers_dict`.

Une fois les informations renseignées, cliquez sur **Créer la table**.

La table est alors créée dans votre base de données. Elle est automatiquement ajoutée à votre projet QGIS et sélectionnée comme couche des déclarations si son chargement réussit.

Enregistrez votre configuration ainsi que votre projet QGIS.

> **ATTENTION :** La création de la table intervient dès que vous cliquez sur **Créer la table**. L'annulation ou la fermeture de la fenêtre de configuration ne supprime pas la table de votre base de données.

## Les informations enregistrées

Lors de la finalisation d'un dossier, DICT Gestion enregistre différentes informations issues de la déclaration chargée ainsi que le résultat de l'analyse des réseaux.

Ces informations sont réparties en plusieurs catégories.

| Catégorie | Informations enregistrées |
|---|---|
| Déclaration | Numéro de téléservice, type de déclaration, référence d'affaire et date de déclaration. |
| Déclarant | Dénomination, coordonnées postales, personne à contacter, téléphone et adresse électronique. |
| Travaux | Adresse, commune, description, date de début, durée et natures des travaux. |
| Analyse des réseaux | Présence ou absence de réseaux concernés et types de réseaux détectés. |
| Traitement | Identifiant de connexion de l'utilisateur ayant traité le dossier. |

L'emprise des travaux est également enregistrée sous la forme d'une géométrie polygonale multipartie, dans le système de coordonnées Lambert-93.

Cette géométrie correspond à l'emprise issue de la déclaration. Elle ne correspond ni à la zone de recherche utilisée pour la détection des réseaux, ni à la couverture des folios.

> **NOTE :** La sauvegarde concerne uniquement les données géographiques et attributaires des déclarations. Elle ne constitue pas une sauvegarde complète des dossiers de réponse. La couche des déclarations ne contient pas les documents de réponse générés par DICT Gestion. Les récépissés, plans et annexes restent enregistrés dans le dossier de réponse.
>
> Les informations modifiées manuellement dans le récépissé PDF ne sont pas répercutées dans la couche des déclarations.

## Fonctionnement de la sauvegarde des déclarations

Une fois la fonctionnalité configurée, l'enregistrement intervient automatiquement lors de la finalisation du dossier.

DICT Gestion utilise le numéro de téléservice et le type de déclaration pour identifier chaque dossier dans la couche des déclarations.

Deux situations sont alors possibles :

- **Enregistrement d'un nouveau dossier**  
Si aucun dossier correspondant n'est présent dans la couche, DICT Gestion crée une nouvelle entité contenant l'emprise et les informations de la déclaration.

- **Mise à jour d'un dossier existant**  
Si un dossier correspondant est déjà présent dans la couche, DICT Gestion met à jour sa géométrie et les informations qui lui sont associées.  
Ce fonctionnement permet de reprendre et de finaliser à nouveau un dossier sans créer systématiquement une nouvelle entité.  
Les anciennes valeurs sont remplacées par celles de la déclaration actuellement traitée. Le plugin ne conserve pas d'historique des modifications successives.  

> **IMPORTANT :** Le numéro de téléservice et le type de déclaration permettent conjointement d'identifier un dossier.
>
> Si plusieurs entités correspondent à ces deux informations, DICT Gestion interrompt l'opération et vous invite à corriger les doublons présents dans la couche.

## Vérifier la sauvegarde

Une fois votre dossier finalisé, consultez le **Journal des actions** pour vérifier que l'enregistrement s'est correctement déroulé.

Vous pouvez également consulter directement votre couche des déclarations depuis QGIS, notamment en ouvrant sa table attributaire.

<!-- Illustration : table attributaire de la couche des déclarations -->

Vous retrouverez l'ensemble des informations enregistrées et pourrez rechercher un dossier à partir de son numéro de téléservice.

En cas d'échec, consultez les informations disponibles dans le journal afin d'identifier l'origine du problème.

> **ATTENTION :** La finalisation des documents et l'écriture dans la couche des déclarations constituent deux opérations distinctes.
>
> Une erreur lors de l'écriture peut survenir alors que les documents de réponse ont déjà été finalisés. Après avoir corrigé le problème, vous pouvez relancer la finalisation du dossier.
>
> Si des modifications restent en attente dans la couche, vous devez les résoudre dans QGIS avant de poursuivre.

## Personnaliser votre couche des déclarations

La couche des déclarations est une couche vectorielle QGIS que vous pouvez exploiter et personnaliser selon vos besoins.

Vous pouvez notamment :

- Modifier sa symbologie.
- Créer des étiquettes à partir du numéro de téléservice.
- Différencier les déclarations selon leur type.
- Distinguer les dossiers concernés ou non par vos réseaux.
- Configurer des formulaires attributaires.
- Ajouter des champs attributaires complémentaires.

DICT Gestion n'applique aucune symbologie spécifique lors de la création de la couche. Vous êtes donc libre de définir sa représentation cartographique depuis les propriétés de la couche.

Les champs complémentaires ne sont pas directement alimentés par DICT Gestion. Ils peuvent être renseignés manuellement ou bénéficier des valeurs par défaut définies dans QGIS ou dans votre base de données.

> **ATTENTION :** Veillez à conserver les champs nécessaires au fonctionnement de DICT Gestion.
>
> L'ajout d'un champ obligatoire sans valeur par défaut peut empêcher l'enregistrement d'un nouveau dossier.
