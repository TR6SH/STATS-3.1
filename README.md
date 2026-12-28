# TRASHSTATS V3.1 — correctif catalogue

Cette version conserve les pages, le style, les favoris et les scrobbles locaux de TRASHSTATS.

## Correctifs
- La récupération MusicBrainz est mise en file d'attente pour limiter les requêtes.
- Si le filtre avancé MusicBrainz échoue, l'application réessaie sans ce filtre, puis sans filtre de type.
- La discographie reste liée à l'identifiant MusicBrainz de l'artiste sélectionné.
- En cas d'échec réseau/API, le message affiche maintenant le type d'erreur au lieu d'un message générique.
- Le cache du service worker est renouvelé et `app.js` utilise un paramètre de version pour éviter de garder l'ancien JavaScript.
- Les tracklists restent affichées uniquement lorsqu'une édition officielle et ses pistes sont récupérées.

## Installation
Remplacer les fichiers du dépôt par les 7 fichiers de cette archive et valider le commit. Attendre la mise à jour GitHub Pages puis recharger le site. Si l'erreur persiste, le message affiché dans la carte Discographie indiquera maintenant la cause technique.

## Limites
Le catalogue dépend de MusicBrainz et de la disponibilité de son API. Une sortie absente ou mal documentée dans MusicBrainz ne peut pas être garantie. Cette archive n'a pas été déployée sur le dépôt GitHub de l'utilisateur ni testée sur son appareil.
