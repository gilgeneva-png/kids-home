# Le coin des enfants (kids-home)

Site GitHub Pages qui regroupe les coloriages, jeux et histoires faits pour les enfants de Gil (5 et 7 ans).
Adresse : https://gilgeneva-png.github.io/kids-home/

## Ajouter quelque chose

1. Mettre le fichier HTML autonome dans le bon dossier : `coloriage/`, `jeux/`, `histoires/` ou `educatif/`.
2. Ajouter une ligne dans le tableau `ITEMS` de `index.html` (cat, t, d, href, ic ; `age` pour Éducatif : « 5-6 ans » ou « 7-8 ans »). `isNew:1` affiche le badge NOUVEAU ; l'enlever sur l'ancien « nouveau ».
3. Ajouter un retour à l'accueil (`../index.html`) dans la page.
4. Une nouvelle catégorie = une entrée dans `CATS` + un bouton dans `<nav>`.

## Notes

- Section Éducatif : style calme « cahier » (papier ligné, Andika), pas d'arcade. Prochaine idée gardée : la monnaie suisse (payer, rendre la monnaie).

## Règles

- Chaque page est un seul fichier HTML, sans dépendance hors Google Fonts.
- Pensé pour le smartphone d'abord (gros boutons, tactile).
- Clés `localStorage` uniques par page : tout le site partage la même origine.
- Pas de photo ni de vrai nom des enfants : le site est public.
