# Dépannage

Ouvrez **Journal des actions** depuis la barre d’outils **DICT Gestion** et lisez le message associé à l’opération qui a échoué. Les tableaux ci-dessous indiquent quoi vérifier avant de reprendre.

## Démarrage et configuration

| Symptôme | Vérification |
| --- | --- |
| La barre d’outils est absente. | Dans le gestionnaire d’extensions de QGIS, vérifiez que **DICT Gestion** est installée et activée. Vérifiez aussi que la barre d’outils est affichée. |
| **Ouverture de DICT Gestion impossible** s’affiche. | Dans **Chemin**, renseignez **Dossier de sortie des exports**, puis réessayez. Vérifiez vos droits d’écriture si le plugin échoue ensuite à créer un dossier. |
| **Style QML invalide** s’affiche. | Dans **Styles**, choisissez un fichier QML disponible et compatible, ou videz le champ pour reprendre le style par défaut. |

## Chargement et détection des réseaux

| Symptôme | Vérification |
| --- | --- |
| Le journal affiche **Erreur lors du chargement**. | Lisez le détail. Vérifiez que le fichier sélectionné est bien le XML de la déclaration et que le projet QGIS ouvert contient les couches et mises en page attendues. |
| Un gabarit est indisponible. | Vérifiez que la mise en page existe dans le projet et que sa carte principale a l’identifiant `Carte`. Si le journal annonce la sélection d’un autre gabarit, vérifiez ce choix dans **Mise en page**. |
| Un réseau est sans couche ou sa couche est indisponible. | Dans **Réseaux**, associez au moins une couche valide à chaque type configuré. Enregistrez le projet et rechargez le XML après correction. |
| Aucun réseau n’est détecté alors que vous en attendez un. | Vérifiez l’emprise affichée, les associations dans **Réseaux**, la couverture des données et les systèmes de coordonnées des couches. Rechargez le XML après correction. |

## Plans et récépissé

| Symptôme | Vérification |
| --- | --- |
| Le bouton du récépissé est grisé. | Attendez la fin de l’export. Si des réseaux sont concernés, l’export des plans doit être terminé. Consultez les erreurs du journal si le bouton reste grisé. |
| Aucun folio ne peut être exporté. | Vérifiez qu’il reste au moins un folio et quittez le mode édition de la couche **Folios**. |
| Le complément DXF ou Shape échoue. | Vérifiez la visibilité des couches réseau, y compris celle de leurs groupes dans QGIS, et la présence de réseaux autour de l’emprise. Pour le DXF, vérifiez la présence de couches linéaires visibles. Relancez l’export. |
| Le récépissé existant contient des informations dépassées. | Réexportez les plans si nécessaire, puis [régénérez le récépissé](). |

## Finalisation et suivi

| Symptôme | Vérification |
| --- | --- |
| Le récépissé est introuvable ou son remplacement échoue. | Vérifiez sa présence dans le dossier de sortie et son nom. Sauvegardez les corrections et fermez le document dans votre lecteur PDF avant de réessayer. |
| Une annexe bloque la finalisation. | Vérifiez que le **Dossier des annexes** est accessible et qu’une annexe ne risque pas d’écraser un fichier différent dans le dossier de sortie. |
| La couche des dossiers refuse l’enregistrement. | Vérifiez la couche sélectionnée, les droits de modification et le détail affiché dans le journal. Quittez le mode édition et retirez les filtres de la couche. Si les fichiers sont déjà finalisés, corrigez l’écriture avant de relancer la finalisation. |

## Envoi par courriel

| Symptôme | Vérification |
| --- | --- |
| Le bouton d’envoi est grisé. | Activez **Activer l'envoi d'emails** dans **Email** et vérifiez que le dossier a été finalisé. |
| Le message dépasse la limite de taille. | Sélectionnez **Modèle avec lien de téléchargement** et fournissez un lien de partage valide. |
| L’envoi échoue malgré un destinataire renseigné. | Vérifiez **Serveur**, **Port**, **Sécurité**, l’identifiant et le mot de passe. Utilisez **Envoyer un email de test** pour vérifier les réglages. |

<!--
Capture du Journal des actions après une erreur de chargement reproductible
sur un dossier fictif, par exemple une couche réseau configurée devenue
indisponible. Afficher le message complet et repérer la cause à corriger.
Fichier attendu : assets/images/journal-erreur-chargement.png
-->

[Revenir à l’accueil du guide](index.md)
