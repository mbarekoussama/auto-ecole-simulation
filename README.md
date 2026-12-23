# Motiva — simulation de gestion d’auto-école

Maquette front-end en HTML, CSS et JavaScript, basée sur le cahier des charges fourni. Elle ne nécessite ni installation ni serveur : ouvrez `index.html` dans un navigateur.

## Parcours de démonstration

- Changez le rôle avec le sélecteur en haut à droite : administratrice, secrétaire, moniteur ou candidat.
- Basculez entre le thème clair et le thème sombre avec le bouton lune/soleil dans l’en-tête ; le choix est mémorisé dans ce navigateur.
- Parcourez les modules dans le menu latéral : tableau de bord, candidats, planning, paiements, examens, véhicules, alertes, statistiques et paramètres.
- Utilisez les formulaires complets de préinscription, candidat, réservation, paiement, examen, véhicule, dépense et compte utilisateur.
- Les formulaires de candidat et de véhicule acceptent des pièces jointes de démonstration. Seuls les noms de fichiers sont gardés dans le navigateur.
- Les saisies vérifient notamment les doublons de CIN et d’immatriculation, les conflits de planning, la catégorie du véhicule et le solde disponible.
- Le module Paiements affiche un seul dossier sélectionné à la fois : forfait, versements et reste à payer.
- Dans l’espace candidat, seul son propre historique est visible et aucun bouton d’ajout de versement n’est proposé. Les rôles administratrice, secrétaire et moniteur peuvent enregistrer un versement.
- Les examens sont présentés dossier par dossier ; le candidat voit uniquement ses propres épreuves et résultats.
- Les notifications visibles dans l’espace candidat sont limitées à son dossier. L’ajout d’un paiement ou d’un examen par l’équipe génère un message destiné au candidat concerné.
- Les formulaires d’ajout et de modification sont disponibles depuis les boutons d’action des tableaux.
- Essayez une double réservation dans le planning pour voir le contrôle de conflit.
- Les changements sont conservés dans le stockage local de ce navigateur. Pour revenir aux données de démonstration initiales, effacez les données de site du navigateur pour cette maquette.

## Limites de la simulation

Les noms, coordonnées et chiffres affichés sont fictifs. Il n’y a pas de serveur, de connexion sécurisée, de synchronisation entre appareils, d’envoi réel d’e-mail/SMS, de stockage de documents, de reçu PDF ou d’export de fichier. Ces éléments nécessitent les services backend décrits dans le cahier des charges.

## Fichiers

- `index.html` : structure de l’application
- `styles.css` : interface responsive
- `app.js` : données fictives, navigation et interactions
# auto-ecole-simulation
