# Party Box — récepteur Google Cast

Page « récepteur » Google Cast de [Party Box](https://github.com/l2c-labs/partybox) (#363) : quand on « caste » une partie
vers une Chromecast, une Google TV ou une Android TV, la télé charge cette page, qui affiche la partie en grand. Le
téléphone lui envoie les écrans de la partie par le canal Cast (espace `urn:x-cast:app.partybox.tv`) ; la page ne
contacte rien d'autre que le SDK Cast de Google.

**Fichiers générés, ne pas modifier à la main** : `index.html` (même affichage que la page TV de l'appli, textes en
français, anglais, espagnol et allemand), `flags/` (drapeaux du Quiz), `version.json`. Pour les mettre à jour, depuis
le dépôt `partybox` (à côté de celui-ci) :

```bash
npm run cast:receiver     # écrit dans ../partybox-tv
```

puis commiter ici et pousser sur `main`.

## Mise en place (une fois)

1. **GitHub Pages** : Settings → Pages → *Deploy from a branch* → branche `main`, dossier `/ (root)`.
   L'adresse sera `https://l2c-labs.github.io/partybox-tv/`.
2. **Google Cast SDK Developer Console** (https://cast.google.com/publish) : application *Custom Receiver*, adresse du
   récepteur ci-dessus. L'identifiant d'application (8 caractères) va dans l'appli Party Box.
3. Tant que l'application Cast n'est pas publiée, déclarer le numéro de série de la Chromecast de test dans la console,
   attendre 15 minutes, redémarrer la Chromecast.
