# Traitement d'une déclaration

Maintenant que votre environnement de travail est configuré et que vous êtes familiarisé avec l'interface de DICT Gestion, vous pouvez commencer à traiter vos premières déclarations.

Ce guide vous accompagne pas à pas dans le traitement d'un dossier, depuis le chargement du fichier XML jusqu'à la préparation de votre réponse.

## Comprendre les étapes du traitement

Le traitement d'une déclaration avec DICT Gestion s'organise autour de plusieurs étapes :

1. Charger la déclaration.
2. Prendre connaissance des informations du dossier.
3. Préparer et exporter les plans, si nécessaire.
4. Préparer le récépissé.
5. Finaliser le dossier.
6. Préparer l'envoi de la réponse, si cette fonctionnalité est configurée.

Certaines de ces étapes sont réalisées automatiquement par le plugin, tandis que d'autres nécessitent votre intervention.

Toutes les déclarations ne suivent pas nécessairement le même parcours. Les actions à réaliser dépendent notamment du résultat de l'analyse des réseaux.

## Étape 1 — Charger la déclaration

Avant de commencer, assurez-vous d'avoir ouvert le projet QGIS contenant les réseaux que vous souhaitez analyser.

1. Depuis la barre d'outils, ouvrez le panneau **DICT Gestion**.
2. Dans la section **Fichier XML**, cliquez sur **Charger un fichier XML**.
![traitement chargement xml](assets/images/traitement-chargement-xml.png)
3. Recherchez et sélectionnez le fichier XML correspondant à la déclaration que vous souhaitez traiter.
![traitement explorateur](assets/images/traitement-explorateur.png)
4. Validez votre sélection.

> **Astuce :** si vos fichiers XML sont régulièrement stockés au même emplacement, vous pouvez définir un dossier d'importation par défaut dans la configuration du plugin.

### Comprendre les traitements automatiques

Lors du chargement d'une déclaration, DICT Gestion réalise plusieurs opérations afin de préparer votre environnement de travail.

Le plugin va notamment :

- Lire les informations contenues dans le fichier XML.
- Renseigner les différentes sections du panneau DICT Gestion.
- Représenter l'emprise des travaux sur la carte.
- Analyser les réseaux configurés dans votre projet QGIS.
- Générer les folios lorsque le résultat du traitement le nécessite.

Vous pouvez suivre ces différentes opérations depuis le **Journal des actions**.

![traitement auto](assets/images/traitement-auto.png)

Si une difficulté survient pendant le chargement, consultez les messages affichés dans le journal afin d'identifier son origine.

Vous pouvez également consulter la rubrique [Dépannage](depannage.md#chargement-et-detection-des-reseaux).

### Comprendre le résultat de l'analyse des réseaux

Une fois les traitements automatiques terminés, deux situations peuvent se présenter.

#### Des réseaux sont concernés

Lorsque le plugin détecte des réseaux concernés par les travaux, il génère automatiquement les folios nécessaires à la préparation des plans.

Ces folios sont directement visibles sur la carte QGIS et pourront être ajustés avant l'export des plans.

<!--
Capture à réaliser : déclaration avec des réseaux concernés.
Afficher l'emprise des travaux, les réseaux et les folios générés.
Fichier attendu : assets/images/traitement-reseaux-concernes.png
-->

#### Aucun réseau n'est détecté

Lorsque le plugin ne détecte aucun réseau concerné par les travaux, le message **Aucun réseau concerné.** apparaît dans le journal des actions.

Dans cette situation, l'étape de préparation et d'export des plans n'est pas nécessaire. Après avoir vérifié les informations de la déclaration, vous pourrez passer directement à la préparation du récépissé.

<!--
Capture à réaliser : déclaration sans réseau détecté.
Mettre en évidence le message Aucun réseau concerné. dans le journal.
Fichier attendu : assets/images/dossier-sans-reseau.png
-->

> **Important :** l'analyse repose sur les données présentes dans votre projet QGIS et sur les associations de couches définies dans la configuration du plugin. Vérifiez la cohérence du résultat avant de poursuivre. Une absence de réseau détecté ne garantit pas, à elle seule, l'absence de réseau sur la zone des travaux.

## Étape 2 — Prendre connaissance des informations du dossier

Une fois la déclaration chargée, les différentes sections du panneau DICT Gestion sont automatiquement renseignées à partir du fichier XML.

Avant de poursuivre, prenez le temps de consulter les informations de la déclaration.

### Vérifier les informations générales

Dans la section **Informations**, vérifiez notamment :

- Le type de demande.
- Le numéro de téléservice.
- L'adresse et la commune des travaux.
- La description des travaux.

Cette première vérification vous permet de vous assurer que le fichier chargé correspond bien à la déclaration que vous souhaitez traiter.

### Consulter les souhaits du déclarant

Dans la section **Souhaits du déclarant**, prenez connaissance des informations relatives à la taille des plans et au format vectoriel.

Ces informations seront utiles lors de la préparation de vos documents cartographiques.

### Localiser les travaux

Sur la carte QGIS, vous pouvez désormais visualiser l'emprise des travaux issue de la déclaration.

Observez sa localisation, son étendue et son environnement afin de mieux comprendre le contexte de la demande.

![traitement informations declaration](assets/images/traitement-informations-declaration.png)

Si des réseaux sont concernés par les travaux, poursuivez avec l'étape 3. Dans le cas contraire, après vérification du résultat de l'analyse, vous pouvez passer directement à l'étape 4.

## Étape 3 — Préparer et exporter les plans

Cette étape concerne les déclarations pour lesquelles des réseaux ont été détectés.

DICT Gestion a déjà généré les folios. Vous pouvez néanmoins adapter leur disposition et choisir les gabarits de mise en page avant de lancer l'export.

### Vérifier les folios

Observez les folios générés sur la carte et assurez-vous que leur couverture est adaptée à la zone des travaux et aux réseaux à représenter.

Si nécessaire, utilisez les outils **Ajouter un folio** et **Retirer un folio** pour ajuster leur disposition.

### Vérifier les gabarits de mise en page

Dans la section **Mise en page** du panneau DICT Gestion, vérifiez les gabarits sélectionnés pour les **Folios** et le **Plan d'ensemble**.

Les gabarits définis dans votre configuration sont sélectionnés par défaut, mais vous pouvez les modifier pour les besoins de la déclaration en cours.

### Lancer l'export

1. Cliquez sur **Exporter les plans**.
2. Suivez le déroulement de l'export dans le **Journal des actions**.
3. Attendez la fin de la génération des documents.
4. Ouvrez les documents produits afin de vérifier leur contenu.

Une coche verte sous le bouton d'export vous indique que l'étape est terminée.

![traitement-export-termine](assets/images/traitement-export-termine.png)

Pour découvrir en détail les outils de gestion des folios et les possibilités d'export, consultez le chapitre [Folios et export des plans](folios-et-export-des-plans.md).

## Étape 4 — Préparer le récépissé

Que des réseaux soient concernés ou non par la déclaration, vous devez maintenant préparer le récépissé de votre réponse.

DICT Gestion facilite cette étape en préremplissant certaines informations à partir de la déclaration et de la configuration du plugin.

1. Cliquez sur le bouton **Récépissé**.  
    ![bouton récépissé](assets/images/bouton_recepisse.png) 

    Le récépissé est automatiquement généré au format PDF et prérempli à partir des informations de la déclaration, de la configuration du plugin et des résultats du traitement.

    Le document s'ouvre ensuite dans le lecteur PDF par défaut de votre ordinateur.

2. Vérifiez les informations préremplies.
3. Complétez ou corrigez les informations si nécessaire.
4. Enregistrez vos modifications depuis votre lecteur PDF.

Le préremplissage vous permet de limiter les saisies répétitives. Il reste toutefois indispensable de vérifier l'ensemble des informations du récépissé avant de finaliser votre réponse.

> **Note :** le champ « Nombre de pièces jointes, y compris les plans » sera automatiquement renseigné lors de la finalisation du dossier. Il n'est donc pas nécessaire de le compléter manuellement.
<!--
Capture à réaliser : exemple de récépissé généré à partir d'une déclaration fictive.
Mettre en évidence les informations préremplies.
Fichier attendu : assets/images/traitement-recepisse.png
-->

## Étape 5 — Finaliser le dossier

Une fois les documents de réponse préparés, vous pouvez procéder à la finalisation du dossier.

Avant de lancer cette étape, assurez-vous que :

- Les plans ont été générés et vérifiés, lorsqu'ils sont nécessaires.
- Le récépissé a été complété et enregistré.
- Les documents correspondent bien à la déclaration en cours de traitement.

Cliquez ensuite sur **Finaliser le dossier**.  
![bouton finaliser](assets/images/bouton_finaliser.png)

### Comprendre la finalisation du dossier

Lors de la finalisation, DICT Gestion réalise automatiquement plusieurs opérations afin de préparer les documents définitifs de votre réponse :

- **Ajout des annexes** : les éventuelles annexes sont intégrées aux documents de réponse.
- **Mise à jour du récépissé** : le nombre de pièces jointes, y compris les plans, est automatiquement renseigné.
- **Aplatissement du récépissé** : les champs modifiables du formulaire PDF sont figés afin de produire un document définitif, tout en conservant les informations renseignées.
- **Enregistrement en base de données** : les informations du dossier sont enregistrées dans la base de données, si cette fonctionnalité a été configurée.

Vous n'avez aucune manipulation supplémentaire à effectuer durant ces opérations.

Vous pouvez suivre leur déroulement depuis le **Journal des actions** et vous assurer que la finalisation s'est correctement déroulée.

<!--
Capture à réaliser : panneau DICT Gestion après la finalisation d'un dossier.
Mettre en évidence les étapes terminées et le résultat de la finalisation dans le journal.
Fichier attendu : assets/images/traitement-dossier-finalise.png
-->

### Retrouver les documents de réponse

Les documents produits sont enregistrés dans le dossier de sortie défini lors de la configuration du plugin.

Vous pouvez également accéder à certains documents PDF directement depuis les liens présents dans le **Journal des actions**.

### Enregistrement en base de données

DICT Gestion propose également une fonctionnalité de suivi des dossiers en base de données.

Pour découvrir son fonctionnement et sa configuration, consultez le chapitre [Sauvegarde des declarations](sauvegarde-des-declarations.md).

## Étape 6 — Préparer l'envoi de la réponse

Si vous avez configuré la fonctionnalité d'envoi par courriel, vous pouvez préparer votre réponse directement depuis DICT Gestion.

Une fois le dossier finalisé, cliquez sur le bouton d'envoi par courriel.

Avant de procéder à l'envoi, prenez le temps de vérifier les informations du message ainsi que les documents qui accompagneront votre réponse.

<!--
Capture à réaliser : interface de préparation du courriel.
Utiliser des coordonnées et une déclaration fictives.
Fichier attendu : assets/images/traitement-envoi-reponse.png
-->

Pour découvrir le fonctionnement de cette fonctionnalité, consultez le chapitre [Envoi par courriel](envoi-par-email.md).

Si cette fonctionnalité n'est pas configurée, vous pouvez retrouver vos documents de réponse dans leur dossier de sortie et les transmettre selon votre méthode habituelle.

---

## Passer à la déclaration suivante

Vous avez terminé le traitement de votre déclaration. Vous pouvez désormais préparer votre environnement de travail pour le dossier suivant.

Deux possibilités s'offrent à vous :

- Cliquer sur **Réinitialiser le dossier et décharger le XML**.
- Charger directement un nouveau fichier XML, après vous être assuré que les opérations en cours sont terminées.

Le plugin retire automatiquement l'emprise et les folios du traitement précédent.

Les documents déjà exportés restent disponibles dans leur dossier de sortie.

> **Attention :** les ajustements manuels apportés aux folios sont propres à la session de traitement en cours. Si vous chargez de nouveau la même déclaration, les folios seront générés à partir du projet et des paramètres du plugin.

## Reprendre une déclaration existante

Vous pouvez également charger de nouveau une déclaration précédemment traitée.

Si le numéro de téléservice et le type de demande sont identiques, DICT Gestion utilise le même dossier de sortie. Le récépissé existant peut alors être rouvert.

Avant de reprendre le traitement, vérifiez les documents déjà présents dans le dossier.

---

**Félicitations, vous avez traité votre première déclaration avec DICT Gestion !**

Vous pouvez désormais approfondir les différentes fonctionnalités du plugin grâce aux chapitres suivants.

**Étape suivante** · [Folios et export des plans](folios-et-export-des-plans.md)