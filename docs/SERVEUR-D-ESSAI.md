# Un serveur d'essai pour manipuler Ti'Cagou

Le but : louer un serveur **quelques heures ou quelques jours**, y installer Ti'Cagou exactement comme en production,
le manipuler (crèches, tablette, téléphones, mises à jour, sauvegardes, restauration, panne), puis le **détruire**.
Seulement des **données fictives** : un serveur d'essai n'a ni contrat de sous-traitance ni avis juridique.

Ce guide reprend [EXPLOITATION.md](EXPLOITATION.md) en raccourci ; quand une étape y renvoie, faites-la telle quelle.
Comptez 2 heures la première fois.

## 1. Louer le serveur (10 minutes)

Prenez un hébergeur qui **facture à l'heure** et permet de détruire le serveur d'un clic (par exemple Hetzner Cloud,
Scaleway, OVHcloud Public Cloud). Vous créez le compte et payez vous-même ; le coût d'un essai de quelques jours reste de
l'ordre de quelques euros.

| Choix | Valeur |
|---|---|
| Système | Ubuntu 24.04 |
| Taille | 4 vCPU, 8 Go de mémoire, 80 Go et plus de disque |
| Accès | votre clé SSH (EXPLOITATION.md § 2.1 explique comment la créer sur Windows) |
| Pare-feu de l'hébergeur | ports 22, 80 et 443 ouverts en entrée |

Notez l'**adresse IPv4** du serveur, par exemple `203.0.113.10`.

## 2. Un nom sans acheter de domaine

Ti'Cagou a besoin de noms (`<crèche>.<domaine>`, `parents.<domaine>`, `console.<domaine>`, `annuaire.<domaine>`) et de
vrais certificats HTTPS : sans eux, les téléphones refusent la connexion. Pour un essai, le service gratuit **sslip.io**
donne des noms qui pointent tout seuls vers votre adresse IP, sans rien configurer :

- domaine de base : l'adresse avec des tirets, suivie de `.sslip.io` : **`203-0-113-10.sslip.io`** ;
- crèche de démonstration : `demo.203-0-113-10.sslip.io`, portail : `parents.203-0-113-10.sslip.io`, etc.

Vérifiez depuis votre PC : `nslookup demo.203-0-113-10.sslip.io` doit afficher `203.0.113.10`.

**Si Caddy n'obtient pas de certificat** (le navigateur affiche une erreur de sécurité, et `docker logs
ticagou-socle-caddy-1` parle de *rate limit*) : sslip.io est partagé par beaucoup de monde et Let's Encrypt limite le
nombre de certificats. Utilisez alors un vrai nom : un sous-domaine de votre domaine (`essai.ticagou.nc` et
`*.essai.ticagou.nc` vers l'IP, EXPLOITATION.md § 1.4), ou un domaine à quelques centaines de francs par an.

## 3. Installer (1 heure)

Suivez EXPLOITATION.md, avec ces différences :

1. **§ 2.1 à 2.4** (connexion, sécurité, Docker) : tels quels. Le § 2.4 (chiffrement du disque) peut être sauté pour un
   essai.
2. **§ 2.5** : le clone HTTPS du dépôt public.
3. **§ 2.6** : votre domaine d'essai à la place de `ticagou.nc` :

   ```bash
   cd /opt/ticagou/ticagou-web/deploy && ./secrets.sh --domaine 203-0-113-10.sslip.io
   ```

   ```bash
   ./creche.sh socle --portail --console
   ```

   ```bash
   ./creche.sh construire 1.0.0
   ```

4. **E-mails** (codes de connexion des parents, factures de la console) : un service d'e-mails avec une offre gratuite
   (Brevo, Mailjet…) ; renseignez `PORTAL_SMTP_*` et `CONSOLE_SMTP_*` dans `socle.env` (`nano socle.env`), puis
   relancez `./creche.sh socle --portail --console`. Sans cela, tout marche sauf la connexion des parents.

## 4. Créer les crèches d'essai (10 minutes)

| Commande | Ce que vous obtenez |
|---|---|
| `./creche.sh demo demo` | « Les P'tits Niaoulis » remplie : 18 mois d'historique, équipe, familles, factures. Sans double authentification. Comptes : [demonstrations.md](commercial/demonstrations.md) (`nathalie.kaloi` / `Niaouli-2026!`). |
| `./creche.sh creer essai` | Une crèche vide : le lien affiché ouvre l'assistant d'installation, comme pour une vraie crèche (double authentification comprise). |
| `./creche.sh annuaire` | Le code à 6 caractères de chaque crèche, pour l'application Direction. |

Console de l'éditeur : `https://console.203-0-113-10.sslip.io/premier-compte?jeton=…` (lien dans la fiche du coffre,
EXPLOITATION.md § 3 bis).

## 5. Manipuler

**Dans le navigateur** : `https://demo.203-0-113-10.sslip.io` (bureau), `/kiosk` sur une tablette (appairage par QR),
`https://parents.203-0-113-10.sslip.io` pour un parent (après une invitation depuis la fiche d'un enfant).

**Avec les vraies applications Android** :

1. GitHub › Actions › **Tests** › *Run workflow* : case « mobile » cochée, et dans « Adresse du portail »,
   `https://parents.203-0-113-10.sslip.io` (sinon l'application Parents chercherait le portail de production).
2. À la fin du run (environ 20 minutes), téléchargez l'artefact `applications-android` et installez les fichiers `.apk`
   sur un téléphone ou une tablette Android (autoriser l'installation d'applications inconnues).
3. Ti'Cagou Direction : « Autre adresse » › `https://demo.203-0-113-10.sslip.io`, ou le code donné par
   `./creche.sh annuaire`. Ti'Cagou Pointage : « Scanner le QR » d'appairage. Ti'Cagou Parents : l'adresse e-mail
   invitée.
4. Sans projet Firebase (PUBLIER-LES-APPLICATIONS.md, étape D), tout marche sauf les notifications.

iPhone : pas d'installation possible sans compte Apple (TestFlight) ; utilisez Safari.

**Les gestes d'exploitation à essayer** (EXPLOITATION.md) :

| À essayer | Commande ou geste | Section |
|---|---|---|
| Abonnement, lecture seule | `./creche.sh abonnement essai …`, puis laisser échoir | § 5 |
| Mise à jour | `git pull`, `./creche.sh construire 1.0.1`, `./creche.sh mettre-a-jour 1.0.1 --toutes` | § 7 |
| Sauvegarde et restauration | Paramètres › Sauvegardes, puis `./creche.sh restaurer essai <archive>` | § 8 |
| Téléphone perdu, mot de passe oublié | `./creche.sh telephone-perdu`, `./creche.sh mot-de-passe` (ou la console) | § 6 |
| Suspendre, reprendre | `./creche.sh suspendre essai`, `./creche.sh reprendre essai` | § 6 |
| Perte totale du serveur | louer un second serveur et refaire § 9 avec la fiche du coffre | § 9 |
| Fin de contrat | `./creche.sh exporter essai`, puis `./creche.sh supprimer essai` | § 10 |

## 6. Détruire le serveur

Dans l'espace de l'hébergeur : **Supprimer** le serveur (et ses instantanés s'il y en a), pour arrêter la facturation.
Effacez aussi la fiche du coffre d'essai de votre PC. Rien ne reste chez sslip.io, qui ne fait que traduire des noms.
