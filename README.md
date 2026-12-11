# NB Security Gabès

Site vitrine en français pour découvrir les services de sécurité et préparer une demande de devis sur WhatsApp.

## Démarrage

Avec Node.js 22.12 ou ultérieur, ouvrir un terminal dans ce dossier puis exécuter :

```sh
npm ci
npm run dev
```

Ouvrir l’adresse locale affichée par Vite.

## Organisation

- `index.html` contient la page et le formulaire de devis.
- `src/style.css` définit le thème et les animations.
- `src/script.js` importe la grille Bootstrap 5 et gère le menu, la FAQ, les compteurs et le formulaire.
- `public/` contient le logo et les illustrations.

Dans la section Services, la grille Bootstrap affiche une carte par ligne sur petit écran et trois cartes par ligne à partir de 992 px.

## Production

Exécuter `npm run build` pour générer le site dans `dist/`. La commande `npm run preview` permet de vérifier cette version localement.

Pour Vercel, utiliser le preset Vite, la racine du dépôt comme dossier du projet, la commande de build `npm run build` et le dossier de sortie `dist`.
