# Compo d'équipe — ITM2(G-Force)

Application web installable pour composer l'équipe de football : terrain, dispositifs, banc, remplacements, partage en image.

## Mettre en ligne sur GitHub Pages

1. Sur github.com, crée un dépôt (par exemple `compo-equipe`), public.
2. Clique sur **Add file > Upload files** et envoie TOUT le contenu de ce dossier :
   `index.html`, `manifest.webmanifest`, `sw.js`, `README.md` et le dossier `icons` (avec ses 4 images).
   Les fichiers doivent être à la racine du dépôt, pas dans un sous-dossier.
3. Va dans **Settings > Pages**. Dans « Build and deployment », choisis **Deploy from a branch**, branche **main**, dossier **/ (root)**, puis **Save**.
4. Après 1 à 2 minutes, l'application est disponible à l'adresse :
   `https://TON-NOM-GITHUB.github.io/compo-equipe/`

## Installer sur le téléphone

- **Android (Chrome)** : ouvre l'adresse, menu ⋮, puis **Installer l'application** (ou **Ajouter à l'écran d'accueil**).
- **iPhone (Safari)** : bouton Partager, puis **Sur l'écran d'accueil**.

L'application marche ensuite sans connexion. Les polices Google ne se chargent qu'avec internet, sinon une police de remplacement est utilisée.

## Compo en direct

Pour relier tous les téléphones, suis `GUIDE-SYNCHRO.md`.

## Faire une mise à jour

Remplace `index.html` sur GitHub, puis dans `sw.js` augmente le numéro de version (`compo-v2` devient `compo-v3`, puis v4, etc.). Sans ça, les téléphones peuvent garder l'ancienne version en mémoire.

## Bon à savoir

- La composition est enregistrée dans le navigateur de chaque téléphone. Elle ne se synchronise pas entre appareils.
- Vider les données du navigateur efface la composition.
- Pour une adresse perso, ajoute un fichier `CNAME` ou règle le domaine dans Settings > Pages.
