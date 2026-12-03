# Publier la boutique sur Render — 5 minutes

Ce dossier contient **toute l'application dans 2 fichiers** : `server.js` (serveur + pages + données) et `package.json`.
Il n'y a rien à installer, aucun dossier `public` à envoyer.

## 1. GitHub
Dans votre dépôt : **Add file → Upload files**, glissez **`server.js`** et **`package.json`**, puis **Commit changes**.
⚠️ Les deux fichiers doivent être à la racine du dépôt (pas dans un sous-dossier).
Si d'anciens fichiers cassés s'y trouvent déjà, supprimez-les avant.

## 2. Render
**New → Web Service** → choisissez le dépôt, puis :

| Réglage | Valeur |
|---|---|
| Language / Runtime | **`Node`** ← le plus important |
| Build Command | `echo ok` (ou laisser vide) |
| Start Command | `node server.js` |

### ❌ « Build failed » avec `mix phx.digest` / `no mix.exs was found`
Render a choisi le langage **Elixir** au lieu de Node. Deux solutions :
1. **Settings** du service → champ **Language** → `Node` → *Build Command* : `echo ok` → *Start Command* : `node server.js` → **Save**, puis **Manual Deploy → Clear build cache & deploy**.
2. Si le champ Language ne se modifie pas : supprimez le service (*Settings → Delete Web Service*) et recréez-le avec **New → Web Service**, en choisissant **Node**.

Le fichier `render.yaml` fourni ici décrit déjà ces réglages : si vous créez le service via **New → Blueprint**, tout est configuré automatiquement.

## 3. Variables (onglet *Environment*)

| Clé | Valeur |
|---|---|
| `TZ` | `Europe/Paris` |
| `ADMIN_PASSWORD` | **obligatoire** : votre mot de passe admin, 10 caractères au moins. Sans lui, personne ne peut se connecter à l'admin en ligne |
| `BOT_TOKEN` | le token donné par @BotFather |
| `TELEGRAM_ADMIN_CHAT_ID` | *(optionnel)* copie des commandes et alertes de connexion sur votre Telegram — envoyez `/id` au bot |
| `ADMIN_2FA` | *(optionnel, recommandé)* `on` = un code à 6 chiffres reçu sur Telegram est demandé après le mot de passe admin — nécessite les deux variables ci-dessus |
| `ADMIN_PASSWORD_RESET` | *(secours)* `on` = mot de passe du panel oublié : `ADMIN_PASSWORD` (10 caractères au moins) fait de nouveau foi. À retirer une fois connecté(e) |
| `WEBAPP_URL` | *(inutile sur Render : l'adresse du service est lue automatiquement)* — seulement avec votre propre nom de domaine |
| `SIGNAL_NUMBER` | *(optionnel)* votre numéro Signal, ex. `+33612345678` — modifiable aussi dans l'admin |

Depuis la version 2.2, **aucun identifiant admin n'est écrit dans `server.js`** (avant, votre numéro et l'empreinte du mot de passe partaient sur GitHub avec le fichier). Définissez `ADMIN_PASSWORD` — et `ADMIN_PHONE` si vous voulez que votre numéro soit demandé en plus — dans *Environment*.
Le mot de passe est stocké **haché** (scrypt) : il n'apparaît en clair nulle part dans le fichier.

### Changer le mot de passe
Panel admin → onglet **Général** → **🔒 Mes identifiants de connexion**. Le changement est immédiat et déconnecte les autres sessions.
⚠️ Sur l'offre gratuite Render (sans disque persistant), ce changement est perdu au redémarrage du service : ajoutez alors
`ADMIN_PHONE` et `ADMIN_PASSWORD` dans *Environment* — ces variables remplacent les identifiants intégrés tant qu'aucun changement n'a été fait depuis le panel (depuis la v1.7 : avant, `ADMIN_PASSWORD` était ignoré).

## 4. Vérifier

**Vérifier la version installée** : panel admin → onglet **Intégrations**, première ligne. La version actuelle est `2.2 — identifiants admin retirés du fichier, vidéo d’ouverture, meilleure offre, stock`.
Elle n'est visible que dans l'admin (elle n'est plus donnée aux visiteurs).

- `https://votre-adresse/` → la boutique s'affiche.
- `https://votre-adresse/admin` → la page « Accès admin ».
- `https://votre-adresse/api/shop` → du texte JSON avec vos produits.
- `https://votre-adresse/healthz` → `ok` (adresse à indiquer dans Render → *Settings → Health Check Path*).

## 5. Telegram
@BotFather → `/newbot` → copiez le token dans `BOT_TOKEN`, redéployez (l'adresse Render est détectée toute seule).
Envoyez ensuite `/start` à votre bot : le bouton **🛍️ Ouvrir la boutique** apparaît.

## Nouveautés v1.5
- **📊 Visites** (1er onglet admin) : visiteurs uniques aujourd'hui / hier / semaine / mois + graphique 30 jours.
- **📰 News** : publiez actus, promos, mises à jour ; onglet *News* dans la boutique avec badge « nouveau ».
- **🔔 Notifications** : bandeaux en haut de l'accueil (option pop-up, date de fin) ; reçus en moins d'une minute par les clients déjà connectés.
- **WhatsApp ou Signal** : renseignez votre numéro Signal dans *Général* ; le client choisit son canal dans le panier.
- **📇 Clients** : chaque numéro de commande est enregistré ; téléchargement en Excel (CSV), texte ou contacts (vCard).

⚠️ Sans disque persistant (Render gratuit), visites, news et numéros clients sont **perdus au redémarrage** comme les commandes : ajoutez un disque (*Disks* → chemin de montage `/opt/render/project/src/data`) ou téléchargez régulièrement la liste clients.
Depuis la v1.8, ce disque conserve **aussi les images et vidéos importées** (elles sont rangées dans `data/uploads`), et le panel admin affiche un bandeau tant que le stockage est temporaire.

## Vidéos des produits
Panel admin → **Produits** → *Modifier*. Un produit peut avoir **une image ET une vidéo** : remplissez les deux champs, ils sont indépendants.
Vidéo : importez un MP4, WEBM ou MOV (80 Mo max) ou collez un lien YouTube, Vimeo ou MP4.
L'**image et la vidéo s'affichent toutes les deux** dans la fiche produit : l'image en haut, la vidéo juste en dessous. Une pastille ▶ marque le produit dans la liste.
Sur un hébergement sans disque persistant (Render gratuit), préférez un **lien** : les fichiers importés sont effacés à chaque redémarrage (avec un disque, ils sont conservés).

## À savoir (offre gratuite Render)
- Le service s'endort après 15 min sans visite ; le premier chargement prend alors ~30 s.
- Le disque n'est pas conservé : à chaque redéploiement ou réveil, la boutique repart du contenu intégré dans `server.js`
  (les 6 produits de départ de la boutique). Les produits, images et commandes ajoutés depuis l'admin en ligne sont perdus.
  Pour garder vos données : disque persistant (offre payante), VPS, ou demandez-moi une version qui les stocke ailleurs.
