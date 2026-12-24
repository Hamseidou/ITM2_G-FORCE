# Compo en direct : relier tous les téléphones

Quand tu changes la formation, un joueur ou un remplacement, tous les autres téléphones reçoivent le changement tout de suite. Toi, tu es l'entraîneur (tu modifies). Les autres sont en lecture seule.

Il faut une petite base de données gratuite chez Google (Firebase). Compte environ 10 minutes, une seule fois.

> Cette version contient déjà l'adresse de ta base (itm2-gforce). Si tu as fait les étapes 1 et 3 ci-dessous, passe directement à l'étape 2.

## 1. Créer la base Firebase

1. Va sur **console.firebase.google.com** et connecte-toi avec ton compte Google.
2. Clique sur **Créer un projet**, nomme-le par exemple `itm2-gforce`, désactive Google Analytics, puis **Créer**.
3. Dans le menu de gauche, ouvre **Build** (ou « Créer »), puis **Realtime Database**, puis **Créer une base de données**.
4. Choisis un emplacement (Belgique ou Europe), puis **Démarrer en mode verrouillé** et **Activer**.
5. Ouvre l'onglet **Règles**, efface tout, colle ceci, puis clique sur **Publier** :

```
{
  "rules": {
    ".read": false,
    ".write": false,
    "compo": {
      ".read": true,
      ".write": true
    }
  }
}
```

6. Ouvre l'onglet **Données** : l'adresse de ta base est écrite en haut, elle ressemble à
   `https://itm2-gforce-default-rtdb.europe-west1.firebasedatabase.app`
   Copie-la.

## 2. Te connecter comme entraîneur

1. Ouvre l'application, touche **Partager**, puis **Synchronisation**.
2. Colle l'adresse de la base.
3. Choisis ton **code entraîneur** (4 caractères ou plus, par exemple `gforce26`). Retiens-le.
4. Touche **Me connecter comme entraîneur**. Le badge passe à « EN DIRECT ».

## 3. Relier l'équipe

- Dans la même page, touche **Copier le lien d'équipe** et envoie ce lien sur WhatsApp.
- Quand un joueur ouvre le lien, son téléphone se connecte tout seul en lecture. Il voit la compo changer en direct.
- Pour que ça marche aussi dans l'application installée sur iPhone (qui garde ses réglages à part), le plus simple est de mettre l'adresse de la base directement dans `index.html` : cherche la ligne `var DEFAULT_DB='';`, écris l'adresse entre les guillemets, enregistre sur GitHub, et augmente le numéro de version dans `sw.js`. Tous les téléphones se connectent alors seuls en lecture. Ou envoie-moi l'adresse et je te refais le zip avec l'adresse déjà dedans.

## Si tu changes de téléphone ou si quelqu'un d'autre doit modifier

Sur le nouveau téléphone : **Partager > Synchronisation**, colle l'adresse, entre ton code, **Me connecter comme entraîneur**. Toute personne qui connaît le code peut modifier.

## Bon à savoir

- La compo est copiée dans chaque téléphone : sans internet, on voit la dernière version reçue.
- Sécurité : l'application n'offre la modification qu'avec le code. Mais les règles ci-dessus laissent techniquement la base ouverte à quiconque connaît son adresse. Ne publie pas l'adresse en dehors de l'équipe. Si quelqu'un abîme la compo, touche **Renvoyer ma compo** pour la rétablir.
- Le plan gratuit de Firebase est très largement suffisant pour une équipe.
