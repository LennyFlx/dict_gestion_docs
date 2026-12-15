
# Structure de la couche de suivi

La fonctionnalité de suivi des dossiers de DICT Gestion repose sur l'utilisation d'une couche vectorielle permettant de conserver l'emprise des travaux et les informations associées aux déclarations traitées.

Pour permettre leur enregistrement, cette couche doit respecter une structure géographique et attributaire spécifique.

Ce chapitre présente les caractéristiques attendues, les informations enregistrées et les règles appliquées par DICT Gestion lors de l'écriture des données.

Pour découvrir comment activer et configurer cette fonctionnalité, consultez le chapitre [Sauvegarde des declarations](sauvegarde-des-declarations.md).

## Structure géographique

### Caractéristiques de la couche

La couche de suivi doit respecter les caractéristiques suivantes :

| Propriété | Valeur attendue |
|---|---|
| Type de couche | Vectorielle |
| Type de géométrie | MultiPolygon |
| Dimension | 2D (XY) |
| Système de coordonnées | RGF93 / Lambert-93 |
| Code EPSG | 2154 |

L'utilisation d'une géométrie de type MultiPolygon permet de représenter les déclarations dont l'emprise est composée de plusieurs zones géographiques distinctes au sein d'une même entité.

### Géométrie enregistrée

La géométrie enregistrée correspond à l'emprise des travaux issue de la déclaration chargée dans DICT Gestion.

Lors de la préparation de l'enregistrement, le plugin :

1. Récupère l'emprise issue de la déclaration.
2. Reprojette sa géométrie en Lambert-93 si nécessaire.
3. Convertit sa géométrie en MultiPolygon.
4. Vérifie que la géométrie obtenue est valide et non vide.

L'emprise enregistrée est indépendante des traitements cartographiques réalisés pour la préparation des plans.

Elle ne correspond donc ni à la zone de recherche utilisée pour la détection des réseaux, ni au rectangle englobant les réseaux concernés, ni aux folios générés par DICT Gestion.

<!-- Illustration : comparaison entre l'emprise enregistrée,
la zone de recherche et les folios générés -->

> **IMPORTANT :** Une géométrie invalide ne peut pas être enregistrée dans la couche de suivi. DICT Gestion ne procède pas à sa réparation lors de cette opération.

## Structure attributaire

La couche de suivi repose sur une structure composée de 28 champs attributaires, auxquels s'ajoute la géométrie de l'entité.

Ces champs permettent de regrouper les informations techniques de suivi, les données de la déclaration, les coordonnées du déclarant, les caractéristiques des travaux et le résultat de l'analyse des réseaux.

Les types présentés dans les tableaux suivants correspondent à ceux utilisés lors de la création automatique d'une table PostgreSQL/PostGIS par DICT Gestion.

> **IMPORTANT :** Les 28 champs doivent être présents dans la couche, sous leurs noms exacts, même lorsque les informations qu'ils contiennent sont facultatives.

### Informations techniques

Ces champs permettent d'identifier chaque entité et de disposer d'informations relatives à sa création.

| Champ | Type | Description |
|---|---|---|
| `id` | bigint | Identifiant unique de l'entité. |
| `created_at` | timestamptz | Date et heure de création de l'entité. |
| `updated_at` | timestamptz | Champ destiné à conserver la date et l'heure de dernière mise à jour. |

Ces trois champs ne sont pas directement renseignés par DICT Gestion.

Dans une table créée depuis le plugin, l'identifiant est généré automatiquement par PostgreSQL. Les champs `created_at` et `updated_at` sont initialisés à la date et à l'heure de création de l'entité.

> **NOTE :** Dans le fonctionnement actuel de DICT Gestion, le champ `updated_at` n'est pas automatiquement actualisé lors de la mise à jour d'un dossier.

### Informations de la déclaration

Ces champs permettent d'identifier la déclaration et de retrouver ses principales références administratives.

| Champ | Type | Description |
|---|---|---|
| `type_demande` | text | Type de déclaration. |
| `no_teleservice` | text | Numéro de téléservice. |
| `no_affaire` | text | Référence d'affaire. |
| `declaration_at` | date | Date de la déclaration. |

Le champ `type_demande` peut contenir les valeurs suivantes :

| Valeur | Type de déclaration |
|---|---|
| `DT` | Déclaration de projet de travaux. |
| `DICT` | Déclaration d'intention de commencement de travaux. |
| `DC` | Déclaration conjointe DT-DICT. |
| `ATU` | Avis de travaux urgents. |

Le numéro de téléservice et le type de déclaration sont indispensables à l'identification du dossier.

### Informations du déclarant

Ces champs regroupent les informations relatives au déclarant et à la personne à contacter.

| Champ | Type | Description |
|---|---|---|
| `dec_denomination` | text | Dénomination du déclarant. |
| `dec_complement_service` | text | Complément de dénomination ou de service. |
| `dec_voie` | text | Voie du déclarant. |
| `dec_lieu_dit_bp` | text | Lieu-dit ou boîte postale. |
| `dec_cp` | text | Code postal du déclarant. |
| `dec_commune` | text | Commune du déclarant. |
| `dec_pays` | text | Pays du déclarant. |
| `dec_personne` | text | Nom de la personne à contacter. |
| `dec_tel` | text | Numéro de téléphone. |
| `dec_email` | text | Adresse électronique. |

Ces informations sont renseignées à partir des données disponibles dans la déclaration.

### Informations des travaux

Ces champs décrivent la localisation, la nature et les caractéristiques des travaux déclarés.

| Champ | Type | Description |
|---|---|---|
| `tvx_adresse` | text | Adresse des travaux. |
| `tvx_cp` | text | Code postal des travaux. |
| `tvx_commune` | text | Commune des travaux. |
| `tvx_code_insee` | text | Code INSEE de la commune des travaux. |
| `tvx_description` | text | Description du projet ou des travaux. |
| `tvx_date_debut` | date | Date prévue de début des travaux. |
| `tvx_duree` | double precision | Durée prévisionnelle des travaux, exprimée en jours. |
| `tvx_nature` | text[] | Liste des natures de travaux déclarées. |

La durée des travaux est enregistrée en jours et peut comporter une partie décimale.

Dans le cas d'un avis de travaux urgents (ATU), la durée initialement exprimée en demi-journées est convertie en jours.

Le champ `tvx_nature` permet de conserver plusieurs natures de travaux au sein d'un même dossier.

### Résultat de l'analyse des réseaux

Ces champs permettent de conserver le résultat de l'analyse des réseaux effectuée par DICT Gestion lors du traitement de la déclaration.

| Champ | Type | Description |
|---|---|---|
| `rep_concerne` | boolean | Indique si au moins un réseau a été détecté. |
| `rep_reseaux` | text[] | Liste des codes des types de réseaux détectés. |

Le champ `rep_concerne` peut prendre deux valeurs :

| Valeur | Signification |
|---|---|
| `true` | Au moins un réseau a été détecté. |
| `false` | Aucun réseau n'a été détecté. |

Le champ `rep_reseaux` contient les codes des types de réseaux identifiés lors de l'analyse. Cette liste est vide lorsqu'aucun réseau n'a été détecté.

Ces informations peuvent notamment être utilisées pour différencier les dossiers concernés et non concernés dans votre environnement cartographique.

> **NOTE :** Le résultat enregistré correspond à l'analyse effectuée par DICT Gestion et ne tient pas compte des éventuelles modifications apportées manuellement au récépissé PDF.

Pour comprendre le fonctionnement de cette analyse, consultez le chapitre [Détection des réseaux et génération des folios](detection-des-reseaux-et-generation-des-folios.md).

### Informations de traitement

Ce champ permet d'identifier l'utilisateur ayant procédé à la finalisation du dossier.

| Champ | Type | Description |
|---|---|---|
| `traite_par` | text | Identifiant de connexion de l'utilisateur ayant traité le dossier. |

Cette information est récupérée automatiquement par DICT Gestion à partir de l'identifiant de connexion de l'utilisateur courant obtenu via QGIS.

## Gestion des valeurs attributaires

### Informations obligatoires

Bien que l'ensemble des 28 champs soit nécessaire au fonctionnement de la couche de suivi, toutes les informations ne doivent pas obligatoirement contenir une valeur.

DICT Gestion exige notamment les informations suivantes lors de l'enregistrement :

- Le numéro de téléservice (`no_teleservice`).
- Le type de déclaration (`type_demande`).
- Le résultat de l'analyse des réseaux (`rep_concerne`).
- L'identifiant de l'utilisateur (`traite_par`).

Les autres informations issues de la déclaration sont renseignées lorsqu'elles sont disponibles.

Les champs techniques `id`, `created_at` et `updated_at` sont gérés par la source de données et ses valeurs par défaut.

### Gestion des listes

Certaines informations peuvent contenir plusieurs valeurs.

C'est notamment le cas des champs `tvx_nature` et `rep_reseaux`, qui permettent respectivement de conserver les différentes natures de travaux et les types de réseaux détectés.

Dans une table PostgreSQL/PostGIS, ces informations sont stockées sous la forme de tableaux de chaînes de caractères (`text[]`).

DICT Gestion retire automatiquement les valeurs répétées de ces listes tout en conservant leur ordre.

Lorsque aucune valeur n'est disponible, une liste vide est enregistrée.

## Identification des dossiers

### Identifiant technique

Le champ `id` constitue l'identifiant technique de chaque entité.

Dans une table créée depuis DICT Gestion, cet identifiant est généré automatiquement par PostgreSQL et constitue la clé primaire de la table.

Il est indépendant du numéro de téléservice de la déclaration.

### Identifiant métier

Pour déterminer si un dossier est déjà présent dans la couche de suivi, DICT Gestion utilise conjointement deux informations :

- Le numéro de téléservice (`no_teleservice`).
- Le type de déclaration (`type_demande`).

Cette association permet d'identifier un dossier indépendamment de l'identifiant technique de l'entité.

Par exemple :

| id | no_teleservice | type_demande |
|---|---|---|
| 1 | 202611300001 | DT |
| 2 | 202611300002 | DICT |
| 3 | 202611300003 | ATU |
| 4 | 202611300001 | DICT |

Les entités 1 et 4 possèdent le même numéro de téléservice, mais correspondent à des types de déclaration différents. Elles sont donc considérées comme deux dossiers distincts par DICT Gestion.

### Contrainte d'unicité

Lors de la création automatique d'une table PostgreSQL/PostGIS, DICT Gestion définit une contrainte d'unicité sur l'association des champs `no_teleservice` et `type_demande`.

Cette contrainte empêche l'enregistrement de plusieurs entités possédant simultanément le même numéro de téléservice et le même type de déclaration.

Lorsqu'une couche existante est utilisée, DICT Gestion ne crée pas automatiquement cette contrainte et ne vérifie pas sa présence.

> **CONSEIL :** Si vous préparez votre propre table de suivi dans une base de données, il est recommandé de définir une contrainte d'unicité équivalente, notamment lorsque plusieurs utilisateurs travaillent simultanément.

## Règles d'enregistrement

Lors de la finalisation d'un dossier, DICT Gestion recherche dans la couche de suivi une entité correspondant au numéro de téléservice et au type de déclaration.

Le résultat de cette recherche détermine l'opération à réaliser.

| Résultat de la recherche | Opération |
|---|---|
| Aucune entité correspondante | Création d'une nouvelle entité. |
| Une entité correspondante | Mise à jour de l'entité existante. |
| Plusieurs entités correspondantes | Interruption de l'opération. |

### Création d'une entité

Lorsqu'un dossier est enregistré pour la première fois, DICT Gestion crée une nouvelle entité contenant :

- La géométrie de l'emprise des travaux.
- Les informations issues de la déclaration.
- Le résultat de l'analyse des réseaux.
- L'identifiant de l'utilisateur ayant traité le dossier.

Les valeurs par défaut définies dans QGIS ou dans la source de données peuvent également être appliquées lors de la création de l'entité.

### Mise à jour d'une entité

Lorsqu'un dossier est déjà présent dans la couche de suivi, DICT Gestion met à jour sa géométrie ainsi que les 25 champs attributaires qu'il renseigne.

Les champs suivants ne sont pas directement modifiés :

- `id`
- `created_at`
- `updated_at`
- Les éventuels champs attributaires complémentaires.

Les informations précédemment enregistrées sont remplacées par celles de la déclaration actuellement traitée, y compris lorsqu'une information facultative n'est plus disponible.

> **IMPORTANT :** DICT Gestion ne conserve pas d'historique des versions successives d'un dossier. La couche de suivi contient les dernières informations enregistrées par le plugin.

## Compatibilité des sources de données

DICT Gestion utilise les mécanismes d'écriture de QGIS pour enregistrer les entités dans la couche de suivi.

La compatibilité d'une source de données dépend donc de sa capacité à respecter la structure attendue et à enregistrer les différents types de valeurs transmis par le plugin.

| Source de données | Compatibilité |
|---|---|
| PostgreSQL/PostGIS | Solution recommandée et prise en charge par la création automatique de table. |
| GeoPackage | Utilisation envisageable, sous réserve de la prise en charge des valeurs transmises, notamment des listes. |
| Shapefile | Incompatible avec la structure attributaire attendue. |
| Couche mémoire | Utilisation temporaire envisageable, sans conservation automatique des données sur disque. |
| Autres sources | Compatibilité dépendante des capacités du fournisseur de données QGIS. |

Le format Shapefile présente notamment des limitations concernant la longueur des noms de champs et les types de données pouvant être stockés.

PostgreSQL/PostGIS constitue la solution recommandée pour disposer d'une couche persistante et exploitable dans un environnement de travail partagé.

> **ATTENTION :** La compatibilité des sources autres que PostgreSQL/PostGIS n'a pas été validée par des tests d'enregistrement. Leur présence dans le sélecteur de couches ne garantit pas leur bon fonctionnement.

## Personnalisation de la structure

### Ajouter des champs complémentaires

La structure attributaire de la couche de suivi peut être enrichie afin de répondre aux besoins spécifiques de votre organisation.

Vous pouvez, par exemple, ajouter des champs permettant de renseigner :

- Un statut de traitement interne.
- Des observations complémentaires.
- Un service responsable.
- Une référence interne.
- Une information relative à l'envoi de la réponse.

Ces champs ne sont pas directement alimentés par DICT Gestion. Ils peuvent être renseignés manuellement depuis QGIS ou bénéficier de valeurs par défaut définies dans votre environnement de travail.

Lors de la mise à jour d'un dossier existant, DICT Gestion ne modifie pas directement ces champs complémentaires.

> **ATTENTION :** L'ajout d'un champ obligatoire ne disposant ni d'une valeur fournie ni d'une valeur par défaut peut empêcher la création d'une nouvelle entité.

### Modifier les champs existants

Les champs attendus par DICT Gestion constituent la structure minimale nécessaire à son fonctionnement.

Il est donc important de conserver leurs noms et des types de données compatibles avec les informations transmises par le plugin.

La suppression ou le renommage d'un champ attendu empêchera l'enregistrement des dossiers.

Une modification de son type, de sa longueur ou de ses contraintes peut également entraîner une erreur lors de l'écriture des données.

## Exploitation des données

Une fois les dossiers enregistrés, la couche de suivi peut être exploitée comme toute autre couche vectorielle dans QGIS.

Les informations disponibles permettent notamment de réaliser :

- Des représentations cartographiques thématiques.
- Des recherches attributaires et spatiales.
- Des statistiques sur les déclarations traitées.
- Des analyses par commune ou par secteur géographique.
- Des analyses selon les types de déclaration.
- Des analyses selon les types de réseaux détectés.

La structure de la couche constitue ainsi une base de travail pour développer vos propres outils de suivi et d'analyse, indépendamment des fonctionnalités proposées par DICT Gestion.
