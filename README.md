# Jeu de flèches : le cube à compliments

Casse-tête 3D pour téléphone : on fait tourner un cube couvert de flèches et on les fait toutes sortir. Une flèche ne sort que si rien n'est sur sa route.

Pas de pub : à chaque erreur, le cœur se brise et il faut écrire un compliment à Wissam pour le réparer. Indices, gommes et baguettes se rechargent de la même façon.

- Tout est dans `index.html` (WebGL, aucune bibliothèque).
- Les niveaux sont générés et toujours faisables ; le même numéro donne toujours le même cube.
- La partie et le carnet de compliments sont gardés sur l'appareil (localStorage). Recharger la page n'efface pas un compliment dû.

## Recevoir les compliments sur son téléphone

1. Installer l'appli gratuite [ntfy](https://ntfy.sh) et s'abonner à un canal au nom long et impossible à deviner.
2. Ouvrir le jeu, sur le téléphone de la personne qui joue, avec ce canal au bout de l'adresse : `…/jeu-de-fleches/#w=NOM-DU-CANAL`. Le jeu s'en souvient ensuite.

Quiconque connaît le nom du canal peut lire les messages : ne jamais l'écrire dans ce dépôt.
