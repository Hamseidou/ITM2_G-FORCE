# Compo en direct : connexion entraîneur par e-mail

Quand tu changes la formation, un joueur ou un remplacement, tous les autres téléphones reçoivent le changement tout de suite. Toi, tu te connectes avec ton e-mail et ton mot de passe. Les autres sont en lecture seule, sans rien à taper.

L'adresse de la base (itm2-gforce) et la clé API sont déjà dans l'application.

## À faire une seule fois dans Firebase (console.firebase.google.com, projet itm2-gforce)

1. **Authentication** > **Commencer** > onglet **Sign-in method** > **E-mail/Mot de passe** > activer le premier interrupteur > **Enregistrer**.
2. **Authentication** > onglet **Users** > **Ajouter un utilisateur** : ton e-mail et un mot de passe (6 caractères ou plus).
3. **Realtime Database** > onglet **Règles** : efface tout, colle ceci en remplaçant ton-email@gmail.com par l'e-mail du compte, en minuscules, puis **Publier** :

```
{
  "rules": {
    ".read": false,
    ".write": false,
    "compo": {
      ".read": true,
      ".write": "auth != null && auth.token.email === 'ton-email@gmail.com'"
    }
  }
}
```

Seul ce compte peut modifier la compo. Les autres peuvent seulement la lire.

## Se connecter comme entraîneur

1. Ouvre l'application, touche **Partager**, puis **Synchronisation**.
2. Entre ton e-mail et ton mot de passe, puis touche **Me connecter**.
3. Le badge « EN DIRECT » apparaît. L'application garde ta connexion sur ce téléphone.

## Pour les autres joueurs

Ils ouvrent simplement le lien de l'application : ils voient la compo en direct, sans compte. Tu peux aussi leur envoyer le lien d'équipe depuis la même page.

## Bon à savoir

- Sans internet, on voit la dernière version reçue.
- Si l'application affiche « Écriture refusée », vérifie l'e-mail écrit dans les règles : il doit être identique à celui du compte, en minuscules.
- Si quelqu'un d'autre doit modifier, crée-lui un compte dans Authentication et ajoute son e-mail dans les règles avec `||` :
  `auth.token.email === 'a@gmail.com' || auth.token.email === 'b@gmail.com'`
