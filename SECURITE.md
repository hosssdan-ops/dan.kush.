# Sécurité — version 2.2

## Nouveautés de la version 2.2

**Plus aucun identifiant admin dans `server.js`** (point 13 de l'audit en 14 points).

- Avant : votre numéro de téléphone et l'empreinte de votre mot de passe étaient écrits dans `server.js`, donc envoyés sur GitHub avec lui. Quiconque voyait le dépôt lisait le numéro et pouvait essayer des mots de passe chez lui, sans aucune limite d'essais.
- Maintenant : le fichier ne contient ni numéro ni empreinte. **En ligne, `ADMIN_PASSWORD` est obligatoire** (10 caractères au moins) ; ajoutez `ADMIN_PHONE` pour que votre numéro soit demandé en plus. Sans `ADMIN_PASSWORD`, personne ne peut se connecter à l'admin en ligne.
- Sur votre ordinateur, rien ne change : votre mot de passe actuel reste dans `data/db.json` (jamais envoyé sur GitHub) et fonctionne comme avant. `ADMIN_PASSWORD` le remplace dès qu'il est défini.
- **À faire de votre côté** : si une ancienne version de `server.js` a déjà été envoyée sur GitHub, l'empreinte y est encore (y compris dans l'historique du dépôt). Choisissez alors un mot de passe **différent** de l'ancien, et gardez le dépôt privé ou recréez-le. N'envoyez jamais les fichiers `server.backup-*.js` ni `MODIFICATIONS-*.diff` : ils contiennent encore l'ancienne empreinte. Attention, l'envoi par le site GitHub ne tient pas compte de `.gitignore`.

**Liste d'IP de l'admin** (point 1)

- Sur cet ordinateur : le fichier `.env` réserve l'admin à l'ordinateur lui-même (`ADMIN_ALLOWED_IPS=127.0.0.1,::1`). Les autres appareils du même Wi-Fi reçoivent « Introuvable » sur `/admin` ; la boutique, elle, reste visible.
- Sur Render : suivez « Mise en route » plus bas après le premier déploiement (l'adresse à autoriser est celle que le serveur en ligne voit, affichée dans Admin → Sécurité).

`server.backup-v2.1.js` est la version précédente. Ne l'envoyez pas sur GitHub.

## Nouveautés de la version 2.1

**Vidéo d'ouverture** — Admin → **Général** → « 🎬 Vidéo d'ouverture ».

- Une courte vidéo plein écran est jouée à l'ouverture de la boutique, avant l'accueil. Pour la changer : « Importer » une autre vidéo (ou coller un lien `https://` vers un fichier MP4), puis **Enregistrer**. Pour l'enlever : décocher la case.
- Réglages : durée maximale à l'écran (2 à 15 s, 5 par défaut) et cadrage (remplir l'écran, ou vidéo entière). Une vidéo verticale remplit mieux un téléphone.
- Elle ne bloque jamais l'entrée : bouton « Passer », arrêt à la durée réglée, et entrée directe si le fichier manque, si le téléphone refuse la lecture automatique (mode économie d'énergie) ou si la vidéo n'a pas démarré au bout de 4 secondes.
- Elle démarre **sans le son** : les navigateurs interdisent la lecture automatique avec le son. Un bouton 🔇 permet au client de l'activer.
- Formats : MP4, WEBM ou MOV, 80 Mo au plus (quelques Mo suffisent pour 5 secondes). Les liens YouTube et Vimeo sont refusés ici : leur lecteur ne peut pas démarrer tout seul.
- **Render gratuit (sans disque)** : une vidéo importée est effacée à chaque redémarrage, et la boutique s'ouvre alors sans vidéo. Dans ce cas, collez plutôt un lien `https://` vers le fichier ; l'admin vous le rappelle.
- Sécurité : seule une adresse `/uploads/…` ou `https://…` est acceptée ; le contenu du fichier importé est vérifié comme pour les vidéos de produits.

`server.backup-v2.0.js` est la version précédente. Ne l'envoyez pas sur GitHub.

## Nouveautés de la version 2.0

**Nouvelles fonctions**

| Fonction | Où la régler | Ce que voit le client |
|---|---|---|
| Meilleure offre | Admin → **Général** → « 🔥 Meilleure offre (accueil) » : produit, titre, phrase d'accroche, ancien prix barré | Un bandeau sur l'accueil, entre la recherche et les catégories. Il disparaît tout seul si le produit est masqué, supprimé ou hors stock (l'admin dit pourquoi). |
| Stock | Admin → **Produits** : bouton « En stock / Hors stock » sur chaque ligne, ou dans la fiche du produit | Une pastille « En stock » ou « Hors stock » sur chaque produit. Un produit hors stock reste visible mais ne peut plus être ajouté au panier ; le serveur refuse aussi la commande. |
| Grammes ou pièces | Admin → **Produits** → fiche → « Quantité vendue en » | « 50 g » ou « 3 pièces » partout : carte, fiche, panier, message de commande. Le poids total ne compte que les produits au gramme. |
| Nom de la boutique | Admin → **Général** → « Nom de la boutique » | La boutique s'appelle **Les Épices**. Le nom reste modifiable ; il sert aussi de titre de page. Un nom déjà personnalisé n'est jamais remplacé. |

**Sécurité renforcée** (second audit, chaque attaque rejouée avant et après correction)

| Faille | Avant | Maintenant |
|---|---|---|
| Serveur gelé par une seule requête | Une « adresse de livraison » de 200 000 espaces bloquait tout le site 25 secondes (plus de boutique, plus de sonde Render). | Les textes des visiteurs sont coupés avant tout traitement : réponse en quelques millisecondes. |
| Bannissement provoqué par un tiers | Une image cachée dans une page d'un autre site, ou un lien piégé cliqué par un client, valait 24 h de bannissement — pour lui et tous ceux qui partagent son adresse (réseau mobile), vous compris. | Une requête déclenchée par un autre site est refusée sans bannir. Sinon, bannissement au 3e piège en 10 minutes (un outil de scan en touche des dizaines). |
| Commandes bloquées pour tout le monde | Des requêtes vides suffisaient à atteindre le plafond horaire de commandes. | Seules les commandes valides sont comptées. |
| Connexion admin bloquée par n'importe qui | De fausses connexions Telegram (sans aucun mot de passe) déclenchaient la suspension générale. | Elles ne comptent plus. Et l'appareil avec lequel vous vous êtes déjà connecté (jeton gardé 90 jours) passe la suspension : des robots ne peuvent plus vous empêcher d'entrer. Le jeton ne remplace ni le mot de passe, ni le code Telegram. |
| Code Telegram : limite de 5 essais contournée | Des essais envoyés en même temps étaient tous comparés. | L'essai est compté avant la comparaison : au 5e, le code est annulé. |
| Numéro de téléphone à la connexion | « 0 » suivi des deux derniers chiffres du numéro suffisait. | La forme locale doit être complète (0 + 8 chiffres au moins). |
| Fichier `.env` | Le commentaire en fin de ligne faisait partie de la valeur : avec `.env.example` copié tel quel, le mot de passe admin devenait le texte du commentaire. | Le commentaire est retiré (une valeur entre guillemets est gardée entière). |
| IPv6 | Limites et bannissements par bloc `/64`, alors qu'une box reçoit souvent un `/56` (256 blocs). | Comptés par bloc `/56`. |
| Numéros WhatsApp / Signal | Envoyés à tout visiteur avec le catalogue. | Donnés seulement au moment de la commande. |
| Mot de passe du panel oublié | Aucun secours une fois le mot de passe changé depuis le panel. | Variable `ADMIN_PASSWORD_RESET=on` (voir plus bas). |
| Base qui grossit sous une attaque | Fichier clients et empreintes de visites sans plafond réel. | Plafonds : 50 000 clients, 20 000 visiteurs uniques comptés par jour. |

**Bugs corrigés**

- **Commande en double** : si la réponse se perdait (réseau mobile), le client recommandait et vous receviez deux commandes. La même commande renvoyée dans les 15 minutes n'est plus enregistrée deux fois.
- **Onglet admin resté ouvert** : il écrasait sans rien dire les produits, catégories, news ou réglages modifiés entre-temps depuis un autre appareil. L'enregistrement est maintenant refusé avec un message : rechargez la page, puis refaites la modification.
- **Commande supprimée** : elle restait comptée dans la fiche du client (nombre de commandes et total).
- **Aperçu en direct** de l'admin : les réglages saisis pendant le chargement de l'aperçu étaient ignorés.
- **Vidéos** : la lecture « à partir de la fin » (certains lecteurs) renvoyait le début du fichier.
- **Formats en double** dans une fiche produit : signalés au lieu d'être retirés en silence.

**Limites connues** : pas de quantité en stock (seulement en stock / hors stock) ; l'ancien prix barré de l'offre est celui que vous saisissez (le prix réel reste celui de la fiche) ; de fausses commandes *valides* peuvent toujours remplir le plafond horaire — `REQUIRE_TELEGRAM=true` les limite aux comptes Telegram.

`server.backup-v1.9.js` est la version précédente. Ne l'envoyez pas sur GitHub.

## Nouveautés de la version 1.9

**Sécurité renforcée**

| Protection | Détail |
|---|---|
| Double authentification | Variable `ADMIN_2FA=on` : après le bon mot de passe, un code à 6 chiffres est envoyé sur votre Telegram (`TELEGRAM_ADMIN_CHAT_ID`) et demandé avant d'ouvrir le panel. Code valable 5 minutes, 5 essais, utilisable une seule fois et seulement depuis le navigateur qui a saisi le mot de passe. Un mot de passe volé ne suffit plus. Nécessite `BOT_TOKEN` et `TELEGRAM_ADMIN_CHAT_ID` ; sans eux elle reste inactive et l'onglet Intégrations le signale. |
| Textes piégés | Nom, téléphone, adresse et note d'une commande tiennent sur une seule ligne, sans caractères invisibles. Avant, un retour à la ligne dans le champ Nom permettait d'écrire une fausse ligne « TOTAL : 1 € » dans le message reçu sur WhatsApp / Telegram. Même nettoyage pour les avis. |
| Lien d'export des clients | Une fois le fichier téléchargé, le lien ne fonctionne plus qu'une minute (au lieu de 5) : retrouvé dans un historique, il ne donne plus la liste. |
| Mot de passe trop court | Un `ADMIN_PASSWORD` de moins de 10 caractères est signalé au démarrage et dans l'onglet Intégrations. |
| Version masquée | Le numéro de version n'est plus donné aux visiteurs (seulement dans l'admin). |

**Bugs corrigés**

- **Avis perdus** : un avis déposé par un client pendant que l'onglet Avis était ouvert était effacé au clic sur « Enregistrer ». Il est maintenant conservé et placé en haut de la liste, et l'onglet relit les avis à chaque ouverture (avant, il fallait recharger la page pour voir les nouveaux).
- **Clients bannis à tort** : une adresse contenant `..` ou `;id` dans ses paramètres (lien partagé du type `/?texte=Bonjour...`) valait 24 h de bannissement. Seules les vraies tentatives (`../`, commandes) sont désormais retenues ; le chemin, lui, reste surveillé comme avant.
- Adresse contenant un caractère nul : erreur 500 au lieu d'un refus propre.
- Admin : le texte de l'onglet Catégories décrivait un ancien affichage ; l'image choisie restait en mémoire après import.

Pour revenir en arrière en cas de blocage : retirez `ADMIN_2FA` chez votre hébergeur et redéployez.

`server.backup-v1.8.js` est la version précédente. Ne l'envoyez pas sur GitHub.

## Nouveautés de la version 1.8

| Sujet | Détail |
|---|---|
| Alertes de connexion | Si `BOT_TOKEN` et `TELEGRAM_ADMIN_CHAT_ID` sont définis, vous recevez un message Telegram à chaque connexion admin par mot de passe, après 5 échecs depuis une même adresse, et quand la connexion est suspendue. |
| Disque Render | Base **et** fichiers importés vivent dans un seul dossier (`data`, réglable par `DATA_DIR`). Avant, les images importées restaient hors du disque et étaient effacées à chaque redémarrage. Bandeau d'alerte dans l'admin tant que le stockage est temporaire. |
| Sonde de santé | `/healthz` répond `ok` avant le pare-feu : à indiquer dans Render (Health Check Path). |
| Base abîmée | `db.json` illisible : le fichier est mis de côté et la boutique repart de la copie `db.json.bak` (faite au démarrage puis toutes les 6 h) au lieu de ne plus démarrer. |
| Commande | Produit retiré ou prix modifié pendant que le client remplit son panier : la commande est refusée avec une explication et le panier se met à jour (avant : commande enregistrée sans l'article, ou à un autre montant). |
| Adresses anormales | `//autre-site/…` : refus propre (400) au lieu d'un chemin lu différemment par le pare-feu et par le routeur. |
| Dépôt GitHub | `.gitignore` fourni : données clients, `.env` et anciennes versions ne partent pas sur GitHub par erreur. |

`server.backup-v1.7.js` est la version précédente. Ne l'envoyez pas sur GitHub.

## Nouveautés de la version 1.7

**Sécurité renforcée**

| Protection | Détail |
|---|---|
| Mot de passe de l'hébergeur | `ADMIN_PASSWORD` remplace désormais le mot de passe intégré à `server.js` (avant, la variable était ignorée). L'empreinte intégrée est lisible par quiconque voit le dépôt GitHub : gardez-le **privé** et définissez `ADMIN_PASSWORD`. L'onglet Intégrations indique quel mot de passe est en vigueur. |
| `admin123` | Accepté uniquement depuis la machine du serveur elle-même, jamais en ligne (quel que soit l'hébergeur). |
| IPv6 | Limites et bannissements comptés par bloc `/64` : un abonné IPv6 ne peut plus changer d'adresse pour les contourner. |
| Session liée au navigateur | Un jeton de session copié sur un autre navigateur est refusé. |
| Verrouillage de connexion | La suspension générale (30 échecs) ne s'applique plus à vos IP autorisées : des robots ne peuvent plus vous empêcher de vous connecter. |
| Fausses commandes en masse | Plafond de 200 commandes par heure toutes IP confondues (`ORDERS_PER_HOUR`). |
| Export Excel | Un client qui écrit une formule à la place de son nom (`=HYPERLINK(…)`) ne peut plus la faire exécuter à l'ouverture du fichier. |
| Données clients | `data/db.json` n'est lisible que par le compte du serveur. |
| Envois lents ou interrompus | Coupés après 30 s ; un import de fichier interrompu est effacé du disque. |
| Proxy non déclaré | Si un proxy est devant le serveur sans `TRUSTED_PROXY_HOPS`, un avertissement s'affiche (onglet Sécurité) et le proxy n'est jamais banni. |

**Bugs corrigés**

- Onglet **Sécurité** de l'admin : tous les boutons plantaient (ajouter ou retirer une IP, enregistrer, bannir, débannir).
- Onglet **Clients** : impossible de supprimer un numéro commençant par `+`.
- Admin sur téléphone : tableaux et en-tête dépassaient de l'écran (bouton de suppression inatteignable).
- Deux commandes pouvaient recevoir la même référence.
- Une commande annulée restait comptée dans le total dépensé du client.
- Une commande très longue n'était pas notifiée sur Telegram (message trop long).
- Admin Telegram : une mini-app restée ouverte plus d'une heure comptait comme un échec de connexion et pouvait vous faire bannir.
- Requêtes mal formées : erreur 500 au lieu d'un refus propre ; fuseau `TZ` mal écrit : serveur qui ne démarrait pas ; fichier effacé pendant sa lecture : serveur qui s'arrêtait.
- Boutique : données de l'appareil abîmées → écran « Connexion impossible » ; message WhatsApp affiché alors qu'aucun canal n'est configuré.
- Page blanche de l'admin en cas d'erreur réseau ; recherche de clients qui interrogeait le serveur à chaque lettre ; liens WhatsApp des commandes toujours en indicatif 33.

`server.backup-v1.6.js` est la version précédente. Ne l'envoyez pas sur GitHub.

## Ce qui protège la boutique
| Protection | Détail |
|---|---|
| En-têtes de sécurité | CSP stricte, HSTS, anti-clickjacking (seuls Telegram et la boutique elle-même peuvent l'afficher dans un cadre), Referrer-Policy, Permissions-Policy, nosniff, COOP/CORP |
| IP réelle non falsifiable | Sur Render : `cf-connecting-ip` (écrit par Cloudflare). L'ancien code lisait la 1re valeur de `X-Forwarded-For`, que n'importe qui pouvait inventer pour contourner toutes les limites. |
| Anti-scan (feroxbuster, gobuster, ffuf, dirsearch, nikto, sqlmap, nuclei…) | Outil reconnu → banni 24 h. Chemin piège (`/.env`, `/.git`, `wp-admin`, `*.php`, `/server.js`, `*.zip`, `../`…) → toujours refusé, banni 24 h au 3e en 10 minutes (jamais si la requête vient d'une page d'un autre site). Plus de 15 erreurs 404 en 1 min (ou 40 en 10 min) → banni 1 h. Une IP bannie reçoit 403 sur tout, donc le scanner ne trouve rien. |
| Récidive | Durée ×4 à chaque nouveau bannissement, 7 jours maximum |
| Limites de débit | 600 requêtes/min par IP (`RATE_LIMIT_PER_MIN`), API publique 120/min, admin 300/5 min, commandes 8/10 min, avis 3/h |
| Connexion admin | 5 échecs → IP bannie 1 h. 30 échecs (toutes IP confondues) → connexion par mot de passe suspendue 15 min. Réponse ralentie après chaque échec. Mot de passe de 10 caractères minimum. `admin123` refusé en ligne. |
| Sessions admin | 24 h maximum, expiration après 4 h d'inactivité, 20 sessions au plus, vraie déconnexion côté serveur |
| Liste d'IP admin | Admin → onglet **🛡️ Sécurité**. Hors liste, `/admin` et toute l'API admin répondent 404 (l'admin semble ne pas exister). |
| Divers | Requêtes d'écriture venant d'autres sites bloquées (CSRF), JSON obligatoire, vérification du vrai format des fichiers importés, protection contre les connexions lentes, plafonds anti-spam (avis en attente, visites) |

## Mise en route (à faire dans cet ordre)
1. Déployez le nouveau `server.js`.
2. Ouvrez Admin → **🛡️ Sécurité** → *Diagnostic de détection d'IP*. Vérifiez que « Votre IP actuelle » est identique à celle affichée par **ipinfo.io**.
3. Cliquez **➕ Ajouter mon IP actuelle**, puis **💾 Enregistrer**.
4. **Indispensable sur Render gratuit** (la liste du panel est effacée à chaque redémarrage) : dans Render → *Environment*, ajoutez
   `ADMIN_ALLOWED_IPS` = `votre.ip,autre.ip` (plages acceptées, ex. `81.12.34.0/24`).
5. Votre IP change souvent (4G/5G) ? Cochez « Autoriser mon compte Telegram admin depuis n'importe quelle IP » et ouvrez l'admin via le bot Telegram (`/admin`).

## Variables d'environnement (toutes facultatives)
| Variable | Rôle |
|---|---|
| `ADMIN_ALLOWED_IPS` | IP ou plages toujours autorisées pour l'admin (permanent) |
| `ADMIN_IP_ALLOWLIST=off` | **Secours** : désactive le filtrage IP si vous êtes bloqué(e). Redéployez, corrigez la liste, puis retirez la variable. |
| `ADMIN_PASSWORD` | Obligatoire si aucun mot de passe n'a été défini depuis le panel (10 caractères au moins) |
| `ADMIN_2FA=on` | Code Telegram demandé après le mot de passe (avec `BOT_TOKEN` et `TELEGRAM_ADMIN_CHAT_ID`) |
| `ADMIN_PASSWORD_RESET=on` | **Secours** : mot de passe du panel oublié. Avec un `ADMIN_PASSWORD` de 10 caractères au moins, efface les identifiants choisis dans le panel au démarrage : `ADMIN_PASSWORD` fait de nouveau foi. Connectez-vous, puis retirez la variable. |
| `RATE_LIMIT_PER_MIN` | Limite globale par IP (600 par défaut) |
| `CLIENT_IP_HEADER` | Force l'en-tête d'IP (`cf-connecting-ip`, `true-client-ip`, `x-forwarded-for`, `x-real-ip`, `none`). Automatique sur Render. |
| `TRUSTED_PROXY_HOPS` | Hébergement derrière votre propre proxy (nginx…) : nombre de proxys de confiance |

## Bloqué(e) hors de l'admin ?
Ajoutez votre nouvelle IP dans `ADMIN_ALLOWED_IPS` sur Render (ou mettez `ADMIN_IP_ALLOWLIST=off`), puis redéployez.
Mot de passe oublié : `ADMIN_PASSWORD_RESET=on` avec un nouvel `ADMIN_PASSWORD`, redéployez, connectez-vous, retirez la variable.

`server.backup-avant-securite.js` est l'ancienne version. Ne l'envoyez pas sur GitHub.
