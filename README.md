# Mot de passe

Jeu de mots en duo, inspiré du jeu télévisé : un joueur fait deviner un mot secret avec des indices d'un seul mot.

- Un seul téléphone qu'on se passe, score commun (coopératif)
- Mode classique (points dégressifs selon le nombre d'indices) et mode chrono
- 1 342 mots en 13 thèmes, sans répétition tant qu'il reste des mots jamais joués
- Application web installable (PWA), hors-ligne, sans publicité

Ajouter des mots : compléter les listes dans `words.js` (les doublons sont ignorés).
Après une modification, incrémenter la version `mdp-vN` dans `sw.js` pour que les téléphones récupèrent la mise à jour.
