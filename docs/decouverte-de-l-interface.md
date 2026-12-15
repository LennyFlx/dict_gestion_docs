# Découverte de l'interface

Maintenant que DICT Gestion est installé et configuré, prenons le temps de découvrir son interface.

Le plugin s'intègre directement à votre environnement QGIS. Ses différents outils vous accompagnent tout au long du traitement d'une déclaration, depuis son chargement jusqu'à la préparation de votre réponse.

L'interface s'organise autour de trois éléments principaux : la barre d'outils, le panneau DICT Gestion et le journal des actions.

![vue d'ensemble QGIS](assets/images/vue-ensemble-interface.png)

## La barre d'outils

La barre d'outils constitue le point d'entrée de DICT Gestion. Elle vous permet d'accéder rapidement aux différents espaces du plugin.

![Barre d'outils DICT Gestion](assets/images/barre_outils.png)

Elle est composée de trois outils :

| Outil | Description |
|---|---|
| **Configuration de DICT Gestion** | Accédez aux paramètres du plugin et personnalisez votre environnement de travail. |
| **Journal des actions** | Consultez les informations et les résultats des opérations réalisées par le plugin. |
| **DICT Gestion** | Ouvrez le panneau principal ainsi que le journal des actions pour commencer à traiter vos déclarations. |

Pour commencer, cliquez sur **DICT Gestion** dans la barre d'outils.

## Le panneau DICT Gestion

Le panneau DICT Gestion est votre espace de travail principal.

Il rassemble les informations de la déclaration en cours de traitement, les paramètres propres au dossier ainsi que les outils nécessaires à la préparation de votre réponse.

<!--
Capture à réaliser : panneau DICT Gestion avec une déclaration fictive chargée.
Identifier les différentes sections du panneau.
Fichier attendu : assets/images/panneau-dict-gestion.png
-->

![paneau dict-gestion](assets/images/panneau-dict-gestion.png)

### Fichier XML

![interface fichier xml](assets/images/interface-fichier-xml.png)

Cette section vous permet de charger une déclaration à partir d'un fichier XML.

Le chemin affiché correspond au fichier actuellement chargé dans le plugin.

Deux actions sont disponibles :

- **Charger un fichier XML** : sélectionnez la déclaration que vous souhaitez traiter.
- **Réinitialiser le dossier et décharger le XML** : quittez le traitement de la déclaration en cours et réinitialisez le panneau.

Cette section constitue le point de départ du traitement d'un dossier.

### Informations

![interface informations](assets/images/interface-information.png)

Une fois la déclaration chargée, les principales informations extraites du fichier XML sont affichées dans cette section.

Vous pouvez notamment retrouver :

- Le type de demande.
- Le numéro de téléservice.
- L'adresse des travaux.
- La commune et son code INSEE.
- La description des travaux.

Ces informations vous permettent d'identifier rapidement le dossier en cours et de prendre connaissance du contexte de la déclaration.

### Souhaits du déclarant

![interface souhaite décalrant](assets/images/interface-souhait-declarant.png)

Cette section rassemble les informations relatives aux souhaits exprimés par le déclarant concernant les documents cartographiques.

Vous pouvez notamment consulter la **Taille des plans** et le **Format vectoriel** renseignés dans la déclaration.

Ces informations vous permettent de prendre connaissance des attentes du déclarant avant de préparer vos documents de réponse.

### Mise en page

![interface miese en page](assets/images/interface-mise-en-page.png)

Lorsque des réseaux sont concernés par les travaux, cette section vous permet de choisir les gabarits utilisés pour la production de vos plans.

Vous pouvez sélectionner indépendamment :

- **Folios** : le gabarit utilisé pour les plans détaillés.
- **Plan d'ensemble** : le gabarit utilisé pour la représentation globale de la zone de travaux.

Les gabarits définis lors de la configuration du plugin sont utilisés par défaut. Vous pouvez toutefois les adapter aux besoins de la déclaration en cours, sans avoir à retourner dans les paramètres du plugin.

Pour en savoir plus sur les gabarits, consultez le chapitre [Installation et configuration](installation-et-configuration.md).

## Les outils de traitement

Dans le panneau DICT Gestion, vous retrouverez six outils qui vous accompagnent dans les différentes étapes du traitement d'une déclaration.

![interface outils](assets/images/interface-outils.png)

| Icône | Action | Description |
|---|---|---|
| ![icon ajout folio](assets/images/bouton_ajout_folio.png)| **Ajouter un folio** | Ajoutez un folio directement depuis la carte. |
| ![icon supprimer folio](assets/images/bouton_suppr_folio.png) | **Retirer un folio** | Retirez un folio depuis la carte. |
| ![icon export](assets/images/bouton_export.png) | **Exporter les plans** | Générez les documents cartographiques associés au dossier. |
| ![icon recepisse](assets/images/bouton_recepisse.png) | **Récépissé** | Générez ou ouvrez le récépissé de la déclaration. |
| ![icon finaliser](assets/images/bouton_finaliser.png) | **Finaliser le dossier** | Finalisez le traitement de la déclaration. |
| ![icon email](assets/images/bouton_email.png) | **Envoi par courriel** | Préparez l'envoi de votre réponse par courriel. |

Vous découvrirez le fonctionnement détaillé de chacun de ces outils dans les prochains chapitres de cette documentation.

> **Astuce :** survolez un bouton avec votre souris pour afficher son infobulle. Celle-ci vous renseigne sur l'action associée à l'outil et, dans certains cas, sur les formats de documents qui seront générés.

### Comprendre l'état des outils

Les outils de traitement évoluent en fonction de l'avancement du dossier.

Certains boutons peuvent être grisés lors du chargement d'une déclaration ou pendant son traitement. Ils deviennent disponibles lorsque les conditions nécessaires à leur utilisation sont réunies.

| Visuel | État | Signification |
|---|---|---|
| ![interface bouton disponible](assets/images/bouton_export.png)  | Bouton disponible | L'action peut être réalisée. |
| ![interface bouton grisé](assets/images/interface-bouton-grise.png) | Bouton grisé | Les conditions nécessaires à l'utilisation de l'outil ne sont pas encore réunies. |
| ![interface coche verte](assets/images/interface-coche-verte.png) | Coche verte | L'étape correspondante a été réalisée pour le dossier en cours. |

<!--
Capture à réaliser : outils de traitement avec une étape terminée.
Mettre en évidence la coche verte et les différents états des boutons.
Fichier attendu : assets/images/etat-des-outils.png
-->

Ces indicateurs vous permettent de visualiser rapidement votre progression et d'identifier les prochaines actions à réaliser.

Toutes les déclarations ne nécessitent pas les mêmes étapes de traitement. Par exemple, lorsqu'aucun réseau n'est détecté, vous pouvez passer directement à la préparation du récépissé, sans produire de plans.

## Le journal des actions

Le journal des actions vous accompagne tout au long du traitement d'une déclaration.

Il vous permet de suivre les opérations réalisées par DICT Gestion, de consulter leurs résultats et d'identifier les éventuelles difficultés rencontrées.

![interface journal des actions](assets/images/interface-journal-actions.png)

### Suivre les opérations

Chaque message du journal vous apporte des informations sur une opération réalisée par le plugin.

Vous pouvez notamment y retrouver :

- L'heure à laquelle une opération a été réalisée.
- Les résultats des différents traitements.
- Les informations relatives à la génération des documents.
- Les éventuels problèmes rencontrés et les éléments à vérifier.

Il est conseillé de consulter régulièrement le journal pendant le traitement d'une déclaration, notamment lors de l'export des plans et de la finalisation du dossier.

### Accéder aux documents générés

Le journal vous permet également d'accéder à certains documents produits par le plugin.

Lorsqu'un message contient un lien vers un document PDF, cliquez sur celui-ci pour ouvrir directement le document, sans avoir à le rechercher dans votre explorateur de fichiers.

![exemple lien fichier](assets/images/exemple_lien_fichier_1.png)
![exemple lien fichier](assets/images/exemple_lien_fichier_2.png)
![exemple lien fichier](assets/images/exemple_lien_fichier_3.png)

Vous pouvez ainsi consulter et vérifier vos documents au fur et à mesure de leur production.

---

**Vous êtes maintenant familiarisé avec l'environnement de travail de DICT Gestion.**

Il est temps de découvrir comment charger et traiter votre première déclaration.

**Étape suivante** · [Charger et traiter un dossier](traitement-declaration.md)