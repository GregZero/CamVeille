# CamVeille

**Transformez un vieux téléphone Android en caméra de surveillance discrète, consultable depuis un autre téléphone ou un PC. Sans serveur à vous, sans compte, sans abonnement.**

👉 **Application :** https://gregzero.github.io/CamVeille/
Version actuelle : **0.3.11** · [Journal des versions](CHANGELOG.md) · [Cahier des charges](docs/CAHIER-DES-CHARGES.md) · [Suivi du développement](docs/SUIVI.md)

<p align="center">
  <img src="docs/captures/03-visionnage.png" width="240" alt="Visionnage en direct">&nbsp;&nbsp;
  <img src="docs/captures/04-medias.png" width="240" alt="Médias du vieux téléphone">&nbsp;&nbsp;
  <img src="docs/captures/02-camera.png" width="240" alt="Page caméra">
</p>

---

## Fonctionnalités

**Sur le vieux téléphone (mode caméra)**
- Caméra avant ou arrière, qualité 480p / 720p / 1080p, micro optionnel.
- **Mode discret** : écran entièrement noir maintenu allumé (Wake Lock), activable sur place ou à distance.
- **Détection de mouvement** : sensibilité réglable, **zone à surveiller** tracée au doigt, photo et/ou clip (prolongé tant que ça bouge), pause entre deux déclenchements.
- **Programmation** : une photo et/ou un clip à intervalle régulier.
- **Plage horaire** : par exemple de 22:00 à 07:00 uniquement.
- **Stockage local** des photos (JPEG) et clips (WebM ou MP4), avec taille maximale et durée de conservation : les plus anciens sont supprimés automatiquement.
- **Mise à jour automatique** de la page, sans interrompre un clip en cours.

**Sur l'appareil qui regarde (mode visionnage)**
- Vidéo **en direct**, son, lampe, changement de caméra, rotation portrait / paysage, plein écran.
- **Enregistrement** de la vidéo et **photo** directement sur l'appareil qui regarde.
- **Galerie des médias** du vieux téléphone : miniatures, filtre, lecture, téléchargement, suppression, **sélection multiple**.
- **Réglages à distance** de toute la surveillance.
- **Appairage en un scan** : un QR code, une seule fois par appareil (ou lien à coller sur un PC).

**Partout**
- 6 **thèmes** (Auto, Nuit, Noir OLED, Clair, Océan, Ambre nuit), 4 **styles de boutons** et 4 **tailles**, au choix sur chaque appareil.
- **Installable comme une application** (icône sur l'écran d'accueil, plein écran).

---

## Captures d'écran

<table align="center">
  <tr>
    <td align="center" width="33%"><img src="docs/captures/01-choix-du-mode.png" width="240" alt="Choix du mode"><br><sub>Choix du mode</sub></td>
    <td align="center" width="33%"><img src="docs/captures/02-camera.png" width="240" alt="Page caméra"><br><sub>Page caméra (vieux téléphone)</sub></td>
    <td align="center" width="33%"><img src="docs/captures/03-visionnage.png" width="240" alt="Visionnage en direct"><br><sub>Visionnage en direct</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/captures/04-medias.png" width="240" alt="Galerie"><br><sub>Galerie du vieux téléphone</sub></td>
    <td align="center"><img src="docs/captures/05-selection.png" width="240" alt="Sélection multiple"><br><sub>Sélection multiple</sub></td>
    <td align="center"><img src="docs/captures/07-zone-de-detection.png" width="240" alt="Zone de détection"><br><sub>Réglages et zone de détection</sub></td>
  </tr>
</table>

<p align="center">
  <img src="docs/captures/08-themes.png" width="760" alt="Thèmes et styles de boutons"><br>
  <sub>Thèmes et styles : Clair + lignes fines · Océan + barre flottante · Ambre nuit + icône et libellé · Noir OLED + pastilles</sub>
</p>

*Les captures ont été réalisées avec une scène simulée à la place d'une vraie caméra.*

---

## Comment ça marche

CamVeille est **une seule page web** (`index.html`) hébergée gratuitement sur GitHub Pages. La même page sert de caméra ou de visionneuse : chaque appareil choisit son rôle une fois pour toutes.

```mermaid
flowchart LR
    A["📹 Vieux téléphone<br/>mode caméra"] <-->|"Vidéo, son, commandes, médias<br/>WebRTC pair-à-pair, chiffré de bout en bout"| B["👁 Téléphone ou PC<br/>mode visionnage"]
    A -. "mise en relation uniquement" .-> R["Relais public PeerJS<br/>+ STUN Google"]
    B -. "mise en relation uniquement" .-> R
    G["GitHub Pages<br/>héberge la page"] -. "chargement de la page" .-> A
    G -.-> B
```

1. **Mise en relation.** Au démarrage, le vieux téléphone s'annonce sur un relais public gratuit (PeerJS) avec un identifiant fixe. L'appareil qui regarde contacte cet identifiant. Le relais ne sert qu'à cet échange de « coordonnées » : il ne voit ni la vidéo ni les données.
2. **Connexion directe.** Les deux appareils ouvrent ensuite une connexion **WebRTC pair-à-pair**, chiffrée de bout en bout (DTLS-SRTP). Si un réseau 4G l'empêche, un relais TURN public prend le relais pour le flux, qui reste chiffré.
3. **Clé secrète.** Le vieux téléphone génère une clé aléatoire, contenue dans le QR code. Sans elle, il refuse toute connexion. « Nouvelle clé » révoque tous les accès.
4. **Commandes et médias.** Lampe, mode discret, réglages, liste des médias, téléchargement des fichiers (par morceaux de 48 Ko) : tout passe par un canal de données sur la même connexion chiffrée.
5. **Stockage.** Les médias restent sur le vieux téléphone, dans l'espace privé du navigateur (OPFS). Ils ne quittent le téléphone que lorsque vous les téléchargez.
6. **Détection de mouvement.** Deux fois par seconde, l'image est réduite à 64×48 pixels en niveaux de gris et comparée à la précédente, dans la zone choisie. Il faut deux images de suite au-dessus du seuil pour déclencher, ce qui évite les faux positifs.
7. **Mises à jour.** À chaque connexion, les deux appareils comparent leur version et le plus ancien se recharge. Le vieux téléphone vérifie aussi toutes les 30 minutes si une version plus récente est en ligne.

---

## Démarrage rapide

1. **Sur le vieux téléphone** : ouvrez https://gregzero.github.io/CamVeille/, choisissez **« Cet appareil est la caméra »** et touchez **Démarrer la caméra**.
2. **Sur l'appareil qui regarde** : ouvrez la même adresse, choisissez **« Regarder une caméra »** et touchez **Scanner le QR code** (la webcam d'un PC fonctionne aussi). Sinon, utilisez « Partager » sur le vieux téléphone pour vous envoyer le lien.
3. **Installez CamVeille comme application** sur le vieux téléphone (bouton « Installer », ou menu ⋮ → « Ajouter à l'écran d'accueil »), lancez-la depuis son icône, touchez l'écran une fois puis passez en **mode discret**.

### Réglages conseillés du vieux téléphone
- Branché sur secteur, luminosité au minimum.
- Options pour les développeurs → **« Rester activé »** (l'écran ne s'éteint jamais pendant la charge).
- Batterie → pas d'optimisation pour le navigateur.
- Épinglage d'écran sur CamVeille.

### Navigateurs
| Rôle | Compatible |
|---|---|
| Caméra | Chrome, Edge, Samsung Internet, Brave, Opera, Firefox récent (Android) |
| Visionnage | Tout navigateur récent : Chrome, Firefox, Edge, Safari (Android, iPhone, PC, Mac) |

Formats : photos en JPEG ; vidéos en **MP4** (H.264) si le navigateur sait l'enregistrer (Chrome récent, Safari), sinon en **WebM** (VP8/VP9, par exemple sous Firefox). Les fichiers WebM se lisent très bien avec VLC.

---

## Vie privée et cadre légal

- Aucun serveur ne stocke vos images. Le relais PeerJS ne voit que deux identifiants aléatoires.
- Le lien d'appairage contient la clé secrète : ne l'envoyez qu'à vous-même.
- En France, filmer une personne à son insu dans un lieu privé est interdit (article 226-1 du code pénal). Prévenez les personnes susceptibles d'être filmées (invités, aide à domicile, nounou…).

## Limites actuelles
- La surveillance ne tourne que tant que la page caméra est ouverte. L'écran reste allumé mais noir : une page web ne peut pas filmer écran éteint.
- Après un rechargement, il faut toucher une fois l'écran du vieux téléphone pour retrouver le plein écran (exigence d'Android).
- Les médias ne sont pas visibles dans la Galerie Android du vieux téléphone : on les consulte depuis CamVeille.
- Certains réseaux 4G nécessitent un relais TURN public, sans garantie de disponibilité.

La suite prévue (plusieurs caméras, partage du lien depuis un visionneur, application Android native…) est détaillée dans le [suivi du développement](docs/SUIVI.md).

---

## Auteurs

- **Greg ([@GregZero](https://github.com/GregZero))** : idée, cahier des charges, choix fonctionnels et d'apparence, tests sur le vrai matériel.
- **Claude (Anthropic)** : conception technique et développement.

## Structure du dépôt

| Fichier | Rôle |
|---|---|
| `index.html` | L'application complète (HTML, CSS, JavaScript) |
| `camera.html` | Ancienne adresse du mode caméra, redirige vers `index.html` |
| `manifest.webmanifest`, `icon-*.png` | Installation comme application |
| `CHANGELOG.md` | Journal des versions |
| `docs/CAHIER-DES-CHARGES.md` | Cahier des charges |
| `docs/SUIVI.md` | Suivi du développement, tests, bugs, feuille de route |
| `docs/captures/` | Captures d'écran |

Bibliothèques chargées depuis jsDelivr : [PeerJS](https://peerjs.com/) 1.5.4 (mise en relation WebRTC), [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 1.4.4, [jsQR](https://github.com/cozmo/jsQR) 1.4.0 (lecture du QR code quand le navigateur n'a pas de lecteur intégré).
