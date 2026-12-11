# L'appli de votre paroisse

Ce dépôt contient seulement **les réglages de votre paroisse** (`paroisse.json`) et une tâche qui publie l'appli sur votre compte Cloudflare.

**L'appli se met à jour toute seule.** Chaque nuit, elle vérifie s'il existe une nouvelle version du modèle et la publie. Vous n'avez rien à faire.

Tout le reste se règle dans l'**espace équipe** de l'appli, sans toucher à ce dépôt : nom de la paroisse, églises, prêtres, horaires, groupes, liens Enoria…

---

## Installer l'appli (une fois, environ 45 minutes, depuis un navigateur)

Pas besoin de Terminal ni de logiciel à installer : tout se fait sur deux sites web.

### 1. Les deux comptes gratuits

Créez-les **au nom de la paroisse**, par exemple avec l'adresse du secrétariat, pas avec un compte personnel. L'appli doit survivre au départ de la personne qui l'installe.

- **Cloudflare**, qui héberge l'appli : https://dash.cloudflare.com/sign-up
- **GitHub**, qui garde vos réglages et fait les mises à jour : https://github.com/signup

Il faut aussi **Enoria**, avec le droit de créer un client (Configuration › Intégrations). Le curé ou l'administrateur Enoria de la paroisse a ce droit.

### 2. Dans Cloudflare : l'identifiant du compte et une clé

1. **Identifiant du compte**. Dans Cloudflare, ouvrez « Workers et Pages ». L'« ID de compte » (Account ID) est affiché à droite. Copiez-le.
2. **Clé**. Elle permet à GitHub de publier l'appli.
   - Ouvrez [ce lien, qui prépare la clé avec les bons droits](https://dash.cloudflare.com/profile/api-tokens?permissionGroupKeys=%5B%7B%22key%22%3A%22page%22%2C%22type%22%3A%22edit%22%7D%2C%7B%22key%22%3A%22workers_scripts%22%2C%22type%22%3A%22edit%22%7D%2C%7B%22key%22%3A%22workers_kv_storage%22%2C%22type%22%3A%22edit%22%7D%2C%7B%22key%22%3A%22account_settings%22%2C%22type%22%3A%22read%22%7D%2C%7B%22key%22%3A%22user_details%22%2C%22type%22%3A%22read%22%7D%5D&accountId=*&zoneId=all&name=Appli%20paroisse).
   - Vérifiez que la page indique bien ces droits : Cloudflare Pages (Edit), Workers Scripts (Edit), Workers KV Storage (Edit) et Account Settings (Read).
   - Cliquez sur « Continue to summary » (continuer), puis sur « Create Token » (créer le jeton).
   - Copiez le jeton : il ne s'affiche qu'une fois.

### 3. Dans GitHub : votre copie de ce dépôt

1. En haut de cette page, cliquez sur **« Use this template » › « Create a new repository »**.
2. Choisissez un nom, par exemple `appli-paroisse-saint-paul`, et cochez **Private** (privé). Cliquez sur « Create repository ».
3. Dans **votre** nouveau dépôt, ouvrez « Settings » › « Secrets and variables » › « Actions » › « New repository secret ». Ajoutez :
   - `CLOUDFLARE_ACCOUNT_ID` : l'identifiant du compte (étape 2.1) ;
   - `CLOUDFLARE_API_TOKEN` : le jeton (étape 2.2).

   Ces deux informations restent secrètes. Ne les mettez jamais ailleurs, ni dans un e-mail ni dans un fichier.

### 4. Les réglages de la paroisse

Ouvrez le fichier `paroisse.json`, cliquez sur le crayon, puis remplissez :

| Champ | Exemple | À quoi il sert |
| --- | --- | --- |
| `projet` | `paroisse-saint-paul` | Nom court : minuscules, chiffres et tirets. L'appli sera à `https://paroisse-saint-paul.pages.dev`. |
| `nomAppli` | `Paroisse Saint-Paul` | Le nom affiché sous l'icône du téléphone. |
| `administrateurs` | `["secretariat@saint-paul.fr"]` | L'adresse du compte Enoria de la personne qui ouvrira l'espace équipe en premier. |
| `couleur` | `#2f4b6e` | La couleur de la barre du téléphone (facultatif). |

Laissez les autres champs comme ils sont. Cliquez sur **« Commit changes »**.

L'installation démarre aussitôt. Suivez-la dans l'onglet **Actions** : au bout de 3 à 5 minutes, « Publier l'appli » passe au vert. Cliquez dessus : le résumé donne l'adresse de l'appli et la suite.

### 5. Le client Enoria (connexion à l'espace équipe)

1. Dans Enoria : Configuration › Intégrations › Ajouter un client :
   - Type : Public
   - Lien de redirection : `https://paroisse-saint-paul.pages.dev/auth/callback` (avec votre adresse)
   - Types d'autorisation : `authorization_code,refresh_token`
   - Autorisations : `openid,profile,email,groups`
2. Copiez le « Client ID » qu'Enoria vous donne. Collez-le dans `paroisse.json`, champ `enoriaClientId`, puis « Commit changes ». L'appli est republiée toute seule.

### 6. Premier passage dans l'espace équipe

Ouvrez `https://votre-adresse/equipe` et connectez-vous avec Enoria. La page « Aujourd'hui » propose **« Bienvenue : réglons votre paroisse »**. Suivez les étapes : identité, églises, prêtres et diacres, horaires, liens Enoria, salles, accès.

---

## Facultatif

Ajoutez ces informations dans « Settings » › « Secrets and variables » › « Actions », puis relancez la publication : onglet Actions › « Publier l'appli » › « Run workflow ».

- **`AGENDAS`** : les agendas Google des messes, une ligne par agenda, sous la forme `Nom | Lieu des messes | adresse secrète iCal`.
  - Pour trouver l'adresse : dans Google Agenda, Paramètres de l'agenda › Intégrer l'agenda › « Adresse secrète au format iCal ».
  - Seules les messes s'affichent dans l'appli, ainsi que les événements dont la description contient `#appli`.
- **`TURNSTILE_SECRET`** : l'anti-robot Cloudflare Turnstile. Mettez aussi sa clé publique dans `paroisse.json`, champ `turnstile`.
- **`STATS_JETON`** : la lecture des statistiques de fréquentation. Avant cela :
  - activez Analytics Engine dans Cloudflare ;
  - mettez `"statistiques": true` dans `paroisse.json`.

  La clé est un jeton Cloudflare avec l'autorisation « Compte › Account Analytics › Lire ».
- **Votre propre domaine** (par exemple `appli.saint-paul.fr`) :
  - dans Cloudflare, Workers et Pages › votre projet › Domaines personnalisés ;
  - puis mettez l'adresse dans `paroisse.json`, champ `adresse`.
- **Votre icône** : déposez vos images dans le dossier `icones` (voir le fichier LISEZMOI.md de ce dossier).

## Les mises à jour

- Chaque nuit, la tâche « Publier l'appli » vérifie s'il existe une nouvelle version **stable** du modèle et la publie. Les nouvelles versions sont d'abord éprouvées dans une paroisse avant d'être déclarées stables.
- Pour publier tout de suite : onglet Actions › « Publier l'appli » › « Run workflow ».
- Si une mise à jour échoue, GitHub vous prévient par e-mail. L'appli en ligne reste alors dans sa version précédente.

## Licence

L'appli est un logiciel libre sous licence GNU AGPL v3 : https://github.com/don-Pierre/appli-paroissiale
