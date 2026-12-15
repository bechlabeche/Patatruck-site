# PATATRUCK, site vitrine

Site d'une seule page pour PATATRUCK, food truck de pommes de terre au four garnies, à emporter, près de Vielsalm (Ardenne belge). Ouverture septembre 2027.

HTML et CSS simples, sans framework.

## Structure

```
index.html      la page (accueil, carte, local, où nous trouver, contact)
style.css       la mise en forme (charte couleurs et polices)
images/         la mascotte et les photos des recettes
```

## Images attendues dans `images/`

- `mascotte.png`
- `simple.jpg`, `classique.jpg`, `fromage.jpg`, `bolo.jpg`, `vege.jpg`, `effilochee.jpg`
- `patate-douce.jpg`, `petit-dej.jpg`, `dauphines.jpg`

Tant qu'une image manque, son cadre reste vide sans casser la page.

## Mise en ligne gratuite avec GitHub Pages

1. Sur github.com, ouvrir le dépôt `bechlabeche/Patatruck-site`.
2. Cliquer sur **Settings** (Paramètres), puis dans le menu de gauche sur **Pages**.
3. Dans **Build and deployment**, choisir **Deploy from a branch**.
4. Choisir la branche à publier (par exemple `main` une fois le travail fusionné, ou `claude/youthful-gauss-t5oh3y`) et le dossier **/ (root)**, puis cliquer sur **Save**.
5. Attendre une à deux minutes. Le site est alors visible sur `https://bechlabeche.github.io/Patatruck-site/`.

Pour modifier le site ensuite : changer les fichiers, les envoyer sur GitHub, et la mise en ligne se met à jour toute seule.

## À compléter

- L'URL de la page Facebook dans `index.html` (section Contact).
- Les courtes descriptions des recettes (marquées par des commentaires `<!-- ... -->` dans `index.html`).
