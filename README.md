# Épisode suivant

Application web personnelle de suivi de séries, conçue pour un usage mobile.

## Fonctions

- Recherche d’une série dans le catalogue public de TVmaze.
- Import de la liste d’épisodes disponible pour la série.
- Cases à cocher et progression sauvegardées dans le navigateur de l’appareil.
- À la coche d’un épisode sauté, choix de cocher ou non les épisodes précédents.
- Petit effet de paillettes quand une série passe au statut « Terminée ».
- Statut « À jour » distinct pour les séries toujours en cours dont tous les épisodes connus sont cochés.
- Dates de diffusion connues et compte à rebours en jours.
- Actualisation manuelle ou automatique à l’ouverture lorsque les données ont plus de 24 heures.
- Export et restauration d’une sauvegarde JSON.
- Rappel discret pour exporter une sauvegarde après 30 jours sans copie.
- Rappels navigateur pour les épisodes diffusés aujourd’hui ou demain, si les notifications sont autorisées. Ils nécessitent que l’application soit ouverte ou récemment ouverte ; aucune notification ne part quand elle est complètement fermée.
- Icônes adaptées à l’installation mobile sur Android et iPhone.
- Avertissement sur les dates TVmaze, qui peuvent différer des plateformes en Belgique.
- Interface installable comme application lorsque le site est hébergé en HTTPS.

## Données et limites

La progression personnelle reste dans le stockage local du navigateur. Elle n’est pas synchronisée entre plusieurs appareils. Les épisodes et dates proviennent de TVmaze ; une date peut manquer ou différer de la disponibilité réelle sur un service de streaming en Belgique. Une connexion Internet est nécessaire pour chercher des séries et actualiser les épisodes. Le crédit TVmaze est affiché dans l’application.

## Fichiers

- `index.html` : application et interface.
- `manifest.webmanifest` : paramètres d’installation mobile.
- `service-worker.js` : cache de l’interface pour une ouverture hors ligne.
- `icon.svg`, `icon-180.png`, `icon-192.png` et `icon-512.png` : icônes de l’application.
