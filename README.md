# Jeu de flèches : le cube à compliments

Casse-tête 3D pour téléphone : on fait tourner un cube couvert de flèches et on les fait toutes sortir. Une flèche ne sort que si rien n'est sur sa route.

Pas de pub : à chaque erreur, le cœur se brise et il faut aller faire un bisou à Wissam, puis toucher « Le bisou est fait » pour rejouer. Indices, gommes et baguettes se rechargent avec un compliment écrit.

- Tout est dans `index.html` (WebGL, aucune bibliothèque).
- Les niveaux sont générés et toujours faisables ; le même numéro donne toujours le même cube.
- La partie et le carnet de compliments sont gardés sur l'appareil (localStorage). Recharger la page n'efface pas un bisou dû.

## Recevoir les compliments par mail

1. Ouvrir `reglage.html` sur le site, entrer son adresse et valider le mail d'activation de [FormSubmit](https://formsubmit.co) (gratuit, sans compte).
2. Copier l'alias reçu dans la constante `BOITE` de `index.html`. Ne jamais y mettre l'adresse mail : le code est public.

## Être prévenu tout de suite sur le téléphone

Installer l'appli gratuite [ntfy](https://ntfy.sh) et s'abonner au sujet écrit dans la constante `SONNETTE` de `index.html`. Chaque compliment fait sonner le téléphone, sans passer par le mail. Ce sujet est visible dans le code public : toute personne qui le trouve peut lire ou envoyer des messages dessus.
