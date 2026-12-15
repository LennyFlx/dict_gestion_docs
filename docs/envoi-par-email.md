
# Envoi par email

DICT Gestion propose une fonctionnalité permettant d'envoyer vos réponses directement depuis QGIS, sans avoir à préparer manuellement un email depuis votre logiciel de messagerie.

Une fois votre dossier finalisé, vous pouvez préparer votre message et transmettre les documents de réponse au déclarant.

Deux modes d'envoi sont proposés :

- L'envoi des documents en pièces jointes.
- L'envoi d'un lien de téléchargement.

L'utilisation de cette fonctionnalité est facultative et nécessite une configuration préalable de votre service de messagerie.

## Configurer l'envoi d'emails

Ouvrez la fenêtre de configuration de DICT Gestion, puis accédez à l'onglet **Email**.

Cochez l'option **Activer l'envoi d'emails** pour activer la fonctionnalité.

![interface configuration email](assets/images/interface-config-email.png)
### Configurer le serveur SMTP

DICT Gestion utilise le protocole SMTP pour envoyer les emails depuis votre service de messagerie.

Pour permettre au plugin de communiquer avec ce service, vous devez renseigner les différents paramètres de connexion dans la section **Serveur SMTP**.

| Paramètre | Description |
|---|---|
| Adresse expéditeur | Adresse email utilisée pour l'envoi des réponses. |
| Nom de connexion SMTP | Identifiant de connexion, lorsqu'il diffère de l'adresse expéditeur. |
| Serveur | Adresse du serveur SMTP de votre service de messagerie. |
| Port | Port utilisé pour communiquer avec le serveur SMTP. |
| Sécurité | Mode de sécurisation de la connexion au serveur. |
| Mot de passe | Mot de passe utilisé pour l'authentification auprès du serveur SMTP. |

Ces paramètres dépendent du service de messagerie utilisé par votre organisation.

> **CONSEIL :** Si vous ne connaissez pas les paramètres SMTP de votre messagerie, rapprochez-vous de votre service informatique ou de votre fournisseur de messagerie.

### Tester la connexion

Une fois les paramètres renseignés, cliquez sur le bouton **Envoyer un email de test**.

DICT Gestion utilise les informations saisies pour envoyer un message de test à l'adresse expéditeur.

Ce test permet de vérifier que le plugin est en mesure d'envoyer un email à partir de la configuration renseignée.

En cas d'échec, vérifiez vos paramètres de connexion ainsi que les informations d'authentification.

## Personnaliser les emails

DICT Gestion permet de personnaliser les messages transmis aux déclarants afin de les adapter aux pratiques et à l'identité de votre organisation.

Depuis l'onglet **Email** de la fenêtre de configuration, vous pouvez personnaliser :

- L'objet des emails.
- Les modèles de message.
- La signature.

Ces éléments constituent une base pour la préparation de vos emails lors de l'envoi des dossiers.

### Les modèles de message

DICT Gestion propose deux modèles de message, correspondant aux deux modes d'envoi disponibles.

| Modèle | Utilisation |
|---|---|
| Avec pièces jointes | Transmission directe des documents de réponse en pièces jointes. |
| Avec lien | Transmission d'un lien permettant au déclarant de télécharger les documents de réponse. |

Chaque modèle peut être personnalisé indépendamment afin de proposer un message adapté au mode de transmission utilisé.

![interface configuration modele email](assets/images/interface-config-modele-email.png)
### Utiliser les variables

Afin de faciliter la rédaction des emails, DICT Gestion permet d'intégrer des variables dans les modèles de message.

Ces variables permettent d'insérer automatiquement certaines informations issues du dossier traité.

Vous pouvez consulter la liste des variables proposées par le plugin en cliquant sur le bouton **Variables disponibles…**.

Lors de la préparation de l'email, les variables utilisées sont remplacées par les informations correspondant au dossier.

Ce fonctionnement permet de personnaliser automatiquement les messages sans avoir à ressaisir les informations de chaque déclaration.

![interface configuration email variables](assets/images/interface-config-email-variables.png)

### Validité du lien de téléchargement

Pour le modèle **Avec lien**, vous pouvez renseigner une durée de validité du lien de téléchargement.

Cette information permet d'indiquer au destinataire pendant combien de temps les documents seront accessibles.

> **IMPORTANT :** La durée de validité renseignée dans DICT Gestion est uniquement utilisée dans le contenu du message. Elle ne configure pas automatiquement l'expiration du lien de téléchargement.
>
> Vous devez définir la durée de validité effective depuis votre service de partage de fichiers.

### Tester un modèle de message

Le bouton **Envoyer un test de ce modèle** permet de vérifier le rendu d'un modèle avant de l'utiliser pour transmettre vos réponses.

Vous pouvez ainsi vérifier le contenu du message et vous assurer que sa présentation correspond à vos attentes.

Une fois votre configuration terminée, cliquez sur **Appliquer** ou **Enregistrer** pour conserver vos modifications.

## Préparer l'envoi d'un dossier

L'envoi d'une réponse par email intervient après la finalisation du dossier.

Une fois votre dossier finalisé, cliquez sur le bouton **Préparer et envoyer le dossier par SMTP** depuis le panneau DICT Gestion.

Une nouvelle fenêtre intitulée **Écrire un mail** s'ouvre et vous permet de préparer votre message.

![interface email](assets/images/interface-email.png)

### Vérifier les informations du message

DICT Gestion prépare le message à partir de votre configuration et des informations disponibles dans la déclaration.

Avant de procéder à l'envoi, vérifiez les différents éléments du message.

| Élément | Description |
|---|---|
| À | Adresse email du destinataire, proposée à partir du fichier XML lorsqu'elle est disponible. |
| Objet | Objet du message. |
| Message | Contenu de l'email préparé à partir du modèle sélectionné. |

Vous pouvez adapter le contenu du message avant son envoi afin de transmettre des informations complémentaires au déclarant.

> **CONSEIL :** Vérifiez systématiquement l'adresse email du destinataire ainsi que le contenu du message avant de transmettre votre réponse.

## Choisir un mode d'envoi

Depuis la fenêtre de rédaction, la section **Choisir le modèle de mail** vous permet de sélectionner le mode de transmission des documents.

### Envoi avec pièces jointes

Sélectionnez **Modèle avec pièces-jointes** pour transmettre directement les documents de réponse au destinataire.

Vérifiez la liste des fichiers qui seront joints à votre message avant de procéder à l'envoi.

<!-- Illustration : fenêtre de rédaction avec pièces jointes -->

Ce mode d'envoi permet au déclarant de recevoir directement ses documents dans sa messagerie, sans avoir à utiliser un service de téléchargement externe.

> **ATTENTION :** La taille totale des pièces jointes est limitée à 20 Mo dans DICT Gestion.
>
> Votre service de messagerie peut également imposer ses propres limitations.

Lorsque les documents sont trop volumineux, vous pouvez utiliser le mode d'envoi avec lien de téléchargement.

### Envoi avec lien de téléchargement

Sélectionnez **Modèle avec lien de téléchargement** pour transmettre les documents de réponse à l'aide d'un service de partage de fichiers.

Pour utiliser ce mode d'envoi :

1. Déposez les documents de réponse sur votre service de partage de fichiers.
2. Récupérez le lien de téléchargement généré par ce service.
3. Renseignez ce lien dans le champ prévu à cet effet dans DICT Gestion.
4. Vérifiez le contenu du message.

![interface email lien](assets/images/interface-email-lien.png)  

Le destinataire pourra alors accéder aux documents de réponse depuis le lien transmis dans l'email.

Ce mode de transmission est particulièrement adapté aux dossiers comportant des documents volumineux.

> **NOTE :** DICT Gestion ne se charge pas de déposer les documents sur un service de partage de fichiers ni de générer le lien de téléchargement. Ces opérations doivent être réalisées en dehors du plugin.

## Envoyer la réponse

Une fois votre message préparé, assurez-vous que :

- L'adresse email du destinataire est correcte.
- L'objet et le contenu du message sont adaptés au dossier.
- Les pièces jointes correspondent aux documents à transmettre, ou que le lien de téléchargement renseigné est valide.

Cliquez ensuite sur le bouton **Envoyer**.

DICT Gestion transmet le message en utilisant le serveur SMTP configuré.

Un message de confirmation vous informe lorsque l'envoi a réussi.

## En cas d'échec de l'envoi

Plusieurs situations peuvent empêcher l'envoi d'un email, notamment une configuration SMTP incorrecte, un problème de connexion ou une erreur d'authentification.

Si une erreur survient, consultez le message affiché par DICT Gestion afin d'en identifier l'origine.

Pour retrouver les problèmes les plus courants et les solutions associées, consultez le chapitre [Dépannage](depannage.md).
