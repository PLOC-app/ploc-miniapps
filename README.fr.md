# PLOC Mini Apps

🌐 [English](README.md) | **Français**

Bibliothèque communautaire de mini-apps prêtes à l'emploi pour [PLOC](https://www.ploc.co), l'application de gestion de
cave à vins. Une mini-app est une page web que PLOC ouvre dans son propre écran et qui peut utiliser le SDK PLOC pour
lire votre cave.

**Galerie : <https://ploc-app.github.io/ploc-miniapps/>** : choisissez une mini-app, touchez *Install in PLOC* ou
scannez un QR code. La galerie est en anglais.

## Installer une mini-app

Vous devez être connecté à votre compte PLOC.

- Sur votre téléphone : ouvrez la galerie, choisissez une mini-app, touchez **Install in PLOC**.
- Ou à la main, avec l'adresse de la mini-app (affichée sur chaque page de la galerie) :
  1. Dans PLOC, ouvrez le menu : glissez depuis l'accueil ou touchez le bouton burger.
  2. Allez dans **Services > Mini-apps**, puis touchez **Ajouter une mini-app**.
  3. Collez l'adresse : `https://ploc-app.github.io/ploc-miniapps/<slug>/`

`<slug>` est l'identifiant de la mini-app, qui est aussi le nom de son dossier dans ce dépôt : `tonight-pick`, par exemple.

Les mini-apps sont actuellement toutes en français. La galerie indique les langues de chacune (`FR`, `EN`...).

### Autorisations

Une mini-app n'a pas accès à votre cave tant que vous ne l'avez pas autorisée. PLOC demande séparément :

- **l'accès en lecture** : consulter les données de votre cave ;
- **l'accès en écriture** : modifier ces données.

À chaque demande, vous pouvez autoriser pour la session, toujours autoriser ou refuser. Pour retirer les autorisations,
allez dans **Services > Mini-apps**, touchez **Branchée** sur la mini-app et confirmez : elle devra vous les redemander.

Les mini-apps qui modifient des données l'indiquent dans leur en-tête avec `ploc:permissions` = `write`. Le code source
est public : lisez-le avant d'installer.

## Ressources

- [SDK JS PLOC](https://github.com/PLOC-app/ploc-app-js-sdk) : l'objet `sdk`, le catalogue de l'API et les types TypeScript.
- [Skills PLOC](https://github.com/PLOC-app/ploc-skills) : le skill qui permet à un assistant IA d'écrire des scripts et des mini-apps PLOC.
- [Scripts PLOC](https://github.com/PLOC-app/ploc-scripts) : la même galerie, pour les scripts.
- [Communauté PLOC](https://www.ploc.co/community/) : posez vos questions et partagez vos créations.

## Partager une mini-app

1. Écrivez-la (avec le [skill PLOC](https://github.com/PLOC-app/ploc-skills) si vous le souhaitez) et testez-la dans PLOC.
2. Ajoutez `miniapps/<slug>/index.html` en partant de [`TEMPLATE.html`](TEMPLATE.html).
3. Ouvrez une pull request. Voir [`CONTRIBUTING.md`](CONTRIBUTING.md) (en anglais).

## Contenu du dépôt

| Chemin | Contenu |
|---|---|
| `miniapps/<slug>/index.html` | une mini-app par dossier (avec ses propres fichiers statiques et un `preview.png` facultatif), dont les balises `<meta>` contiennent l'en-tête destiné à la galerie |
| `TEMPLATE.html` | point de départ d'une nouvelle mini-app |
| `tools/validate.mjs` | vérifie les mini-apps (`node tools/validate.mjs`) |
| `tools/build-site.mjs` | génère la galerie et `catalog.json` dans `_site/` (`node tools/build-site.mjs`) |
| `site/` | bibliothèque de QR codes (MIT), logo et icônes PLOC utilisés par la galerie |
| `.github/workflows` | `validate.yml` à chaque pull request, `pages.yml` publie la galerie quand `main` change |

`catalog.json` est généré, il ne se modifie jamais à la main. Il est publié à l'adresse `<galerie>/catalog.json`.

### Ce qui est publié

```
<galerie>/<slug>/            la mini-app, copiée telle quelle : c'est l'adresse que PLOC installe
<galerie>/details/<slug>/    sa page dans la galerie : description, bouton d'installation, QR code, adresse en clair
<galerie>/catalog.json       toutes les mini-apps, avec leur lien d'installation
```

### Lien d'installation

```
ploc://miniapp?v=1&url=<adresse de la mini-app encodée pour une URL>
```

Par exemple `ploc://miniapp?v=1&url=https%3A%2F%2Fploc-app.github.io%2Fploc-miniapps%2Ftonight-pick%2F`.

## Licence

[MIT](LICENSE)
