# Dictionnaire des malaises et des maladies (hors connexion)

Application web installable (PWA) : tout fonctionne sans internet après la première ouverture.

## Publier sur GitHub Pages
1. Créez un dépôt GitHub (privé ou public selon votre choix, voir la note ci-dessous).
2. Déposez à la racine tous les fichiers de ce dossier (`index.html`, `sw.js`, `manifest.webmanifest`, les `.png`).
3. Dans **Settings → Pages**, choisissez **Deploy from a branch**, branche `main`, dossier `/ (root)`.
4. Ouvrez l'adresse `https://VOTRE-NOM.github.io/NOM-DU-DEPOT/` sur votre téléphone.

## Installer sur le téléphone
- **iPhone (Safari)** : Partager → *Sur l'écran d'accueil*.
- **Android (Chrome)** : menu ⋮ → *Installer l'application* (ou *Ajouter à l'écran d'accueil*).

Ouvrez l'app une fois en ligne pour qu'elle se mette en cache. Ensuite, elle marche en mode avion.

## Mettre à jour
Modifiez `index.html`, puis changez le numéro `CACHE = 'dico-v1'` dans `sw.js` (par ex. `dico-v2`).

## Note
`index.html` contient le texte complet du livre de Jacques Martel (éditions Quintessence). Un dépôt public ou une page GitHub Pages l'exposerait à tout le monde : gardez cet usage personnel.
