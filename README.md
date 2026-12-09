# TeleCam

**Transformez de vieux téléphones ou des PC en caméras de surveillance discrètes, consultables depuis un autre téléphone ou un PC. Sans serveur à vous, sans compte, sans abonnement.**

👉 **Application :** https://gregzero.github.io/TeleCam/
Version actuelle : **0.9.0** · [Journal des versions](CHANGELOG.md) · [Cahier des charges](docs/CAHIER-DES-CHARGES.md) · [Suivi du développement](docs/SUIVI.md)

*TeleCam s'appelait auparavant CamVeille.*

<p align="center">
  <img src="docs/captures/09-mosaique.png" width="240" alt="Mosaïque des caméras">&nbsp;&nbsp;
  <img src="docs/captures/03-visionnage.png" width="240" alt="Visionnage en direct">&nbsp;&nbsp;
  <img src="docs/captures/02-camera.png" width="240" alt="Page caméra">
</p>

---

## Fonctionnalités

**Sur chaque caméra (téléphone ou PC)**
- **Nom unique** (Salon, Entrée, Garage…), choisi au démarrage et modifiable à distance.
- Caméra avant ou arrière, qualité 480p / 720p / 1080p, micro optionnel.
- **Mode discret** : écran entièrement noir maintenu allumé, activable sur place ou à distance.
- **Détection de mouvement** : sensibilité, **zone à surveiller** tracée au doigt, photo et/ou clip prolongé tant que ça bouge.
- **Programmation** (photo ou clip à intervalle régulier) et **plage horaire** (par exemple 22:00 → 07:00).
- **Stockage local** des photos et clips, avec taille maximale et durée de conservation.
- **Accès à cette caméra** : liste des appareils autorisés, avec leurs droits, et retrait un par un.
- **Batterie** visible à distance (Chrome, Edge…), avec alertes chargeur débranché et batterie faible.
- **Économie d'énergie** réglable : qualité, images par seconde, débit, fréquence d'analyse, écran assombri et caméra coupée quand elle ne sert à rien.

**Sur l'appareil qui regarde**
- **Accueil** : mosaïque de toutes les caméras en direct (ordre personnalisable), barre Ajouter / Partager / Réglages, tiroirs, pastilles d'état ; alertes de mouvement et de batterie avec le nom de la caméra.
- Lecteur : direct, son, lampe, caméra avant / arrière, rotation, plein écran, **enregistrement et photo ici** (sur l'appareil qui regarde).
- **Enregistrement et photo sur la caméra** : durée au choix (30 s à 10 min) ou jusqu'à l'arrêt, temps affiché, arrêt à distance.
- **Galerie** des médias de chaque caméra : lecture, téléchargement, suppression, sélection multiple.
- **Réglages à distance** de toute la surveillance.

**Ajouter des caméras et partager l'accès**
- **QR code** affiché par la caméra (agrandissable en plein écran), ou lien à coller.
- **Phrase secrète** (par exemple `tigre-lune-riviere-4271`) : la caméra la tape et rejoint l'appareil qui regarde, sans QR code.
- **Centre** : un appareil partage **toutes ses caméras** avec un autre téléphone ou PC (QR d'invitation ou phrase secrète).
- **Droits par appareil** : « complet » ou « regarder seulement », appliqués par les caméras elles-mêmes, **révocables** à tout moment.

**Partout**
- 6 **thèmes**, 4 **styles** et 4 **tailles** de boutons, au choix sur chaque appareil.
- **Installable comme une application** (icône), adaptée aux encoches et objectifs en façade (marges automatiques, réglage manuel).
- **Mise à jour automatique** de tous les appareils.

---

## Captures d'écran

<table align="center">
  <tr>
    <td align="center" width="33%"><img src="docs/captures/09-mosaique.png" width="240" alt="Mosaïque"><br><sub>Mosaïque des caméras</sub></td>
    <td align="center" width="33%"><img src="docs/captures/03-visionnage.png" width="240" alt="Lecteur"><br><sub>Lecteur en direct</sub></td>
    <td align="center" width="33%"><img src="docs/captures/02-camera.png" width="240" alt="Caméra"><br><sub>Page caméra et son nom</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/captures/04-medias.png" width="240" alt="Galerie"><br><sub>Galerie d'une caméra</sub></td>
    <td align="center"><img src="docs/captures/05-selection.png" width="240" alt="Sélection multiple"><br><sub>Sélection multiple</sub></td>
    <td align="center"><img src="docs/captures/07-zone-de-detection.png" width="240" alt="Zone de détection"><br><sub>Réglages et zone de détection</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/captures/10-centre.png" width="240" alt="Centre"><br><sub>Tiroir « Partager » (centre)</sub></td>
    <td align="center"><img src="docs/captures/13-ajouter.png" width="240" alt="Ajouter"><br><sub>Tiroir « Ajouter »</sub></td>
    <td align="center"><img src="docs/captures/12-acces-camera.png" width="240" alt="Accès"><br><sub>Accès à une caméra</sub></td>
  </tr>
</table>

<p align="center">
  <img src="docs/captures/08-themes.png" width="760" alt="Thèmes et styles de boutons"><br>
  <sub>Thèmes et styles : Clair + lignes fines · Océan + barre flottante · Ambre nuit + icône et libellé · Noir OLED + pastilles</sub>
</p>

*Les captures ont été réalisées avec des scènes simulées à la place de vraies caméras.*

---

## Comment ça marche

TeleCam est **une seule page web** (`index.html`) hébergée gratuitement sur GitHub Pages. Chaque appareil choisit une fois son rôle : **caméra** ou **visionnage**.

```mermaid
flowchart LR
    C1["📹 Caméra « Salon »"] <-->|"vidéo, commandes, médias<br/>WebRTC pair-à-pair chiffré"| V1["👁 PC de Greg<br/>(centre)"]
    C2["📹 Caméra « Garage »"] <--> V1
    C1 <-->|"clé propre, droits limités"| V2["👁 Autre téléphone<br/>(membre du centre)"]
    C2 <--> V2
    V1 -. "carnet des caméras + clés" .-> V2
```

1. **Mise en relation.** Chaque appareil s'annonce sur un relais public gratuit (PeerJS) avec un identifiant aléatoire. Le relais ne sert qu'à échanger des « coordonnées » : il ne voit ni la vidéo ni les données.
2. **Connexion directe.** Les appareils ouvrent ensuite une connexion **WebRTC pair-à-pair**, chiffrée de bout en bout. Sur certains réseaux 4G, un relais TURN public transporte le flux, qui reste chiffré.
3. **Clés.** Chaque caméra a une **clé principale** (dans son QR code) et peut délivrer des **clés propres à chaque appareil**, avec des droits « complet » ou « regarder seulement ». Sans clé valide, elle refuse la connexion.
4. **Vidéo à la demande.** Dans le lecteur, seule la caméra affichée envoie sa vidéo. Les autres restent connectées pour les alertes.
5. **Phrase secrète.** La phrase sert à calculer (SHA-256) une adresse de rendez-vous et une preuve. Elle ne circule jamais sur le réseau.
6. **Centre.** Le centre demande à chaque caméra une clé pour chaque appareil invité, lui envoie le carnet, puis le tient à jour à chaque synchronisation. Retirer un appareil supprime ses clés sur les caméras : tout de suite si elles sont allumées, sinon à leur prochaine connexion.
7. **Stockage.** Les médias restent sur la caméra, dans l'espace privé du navigateur. Ils n'en sortent que lorsque vous les téléchargez.
8. **Détection de mouvement.** Deux fois par seconde, l'image est réduite à 64×48 pixels en niveaux de gris et comparée à la précédente dans la zone choisie. Il faut deux images de suite pour déclencher.
9. **Mises à jour.** À chaque connexion, les appareils comparent leur version et le plus ancien se recharge.

---

## Démarrage rapide

1. **Sur la caméra** (vieux téléphone ou PC) : ouvrez https://gregzero.github.io/TeleCam/, choisissez **« Cet appareil est la caméra »**, donnez-lui un **nom** et touchez **Démarrer la caméra**.
2. **Sur l'appareil qui regarde** : ouvrez la même adresse, choisissez **« Regarder une caméra »**, puis **Ajouter → Scanner son QR code**. Autre possibilité : **Ajouter → Phrase secrète**, puis tapez-la sur la caméra dans « Rejoindre un appareil qui regarde ».
3. **Pour d'autres personnes** : sur votre appareil, **Partager → Inviter un appareil**, choisissez les droits et faites scanner le QR code.
4. **Sur un téléphone caméra** : installez TeleCam comme application (menu ⋮ → « Ajouter à l'écran d'accueil » ou « Installer »), lancez-la depuis son icône, puis passez en **mode discret** (touchez l'écran noir une fois pour masquer les barres d'Android).

### Réglages conseillés
**Téléphone caméra** : branché sur secteur, luminosité au minimum ; Options pour les développeurs → **« Rester activé »** ; pas d'optimisation de batterie pour le navigateur ; épinglage d'écran.

**PC caméra (Windows)** : pendant le verrouillage de session ou la mise en veille, Windows peut suspendre la caméra. TeleCam le signale (« Caméra suspendue ») et reprend tout seul ensuite. Pour filmer en continu :
- Paramètres → Comptes → Options de connexion → « Si vous vous êtes absenté… » : **Jamais** ;
- Paramètres → Système → Alimentation : mise en veille **Jamais** (sur secteur) ;
- pas d'écran de veille avec mot de passe.

### Navigateurs
| Rôle | Compatible |
|---|---|
| Caméra | Chrome, Edge, Firefox récents (Android, Windows, Mac, Linux), Samsung Internet, Brave, Opera |
| Visionnage | Tout navigateur récent (Android, iPhone, PC, Mac) |

Formats : photos en JPEG ; vidéos en **MP4** (H.264) quand le navigateur sait l'enregistrer, sinon en **WebM** (lisible avec VLC). Les fichiers téléchargés portent le nom de la caméra : `telecam_Salon_2026-12-09_13-25-02.jpg`.

---

## Vie privée et cadre légal
- Aucun serveur ne stocke vos images. Le relais ne voit que des identifiants aléatoires.
- Le QR code d'une caméra contient sa **clé principale** : ne l'envoyez qu'à vous-même. Pour donner accès à quelqu'un, préférez une **invitation du centre**, avec des droits limités et révocables.
- En France, filmer une personne à son insu dans un lieu privé est interdit (article 226-1 du code pénal). Prévenez les personnes susceptibles d'être filmées.

## Limites actuelles
- La surveillance ne tourne que tant que la page caméra est ouverte. L'écran est noir mais allumé, et Windows peut suspendre la caméra pendant le verrouillage.
- La phrase secrète et le centre ne fonctionnent que si TeleCam est ouvert sur l'appareil concerné au moment de l'ajout ou de la synchronisation.
- Les médias ne sont pas visibles dans la Galerie Android de la caméra : on les consulte depuis TeleCam.

La suite prévue (application Android native…) est détaillée dans le [suivi du développement](docs/SUIVI.md).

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

Bibliothèques chargées depuis jsDelivr : [PeerJS](https://peerjs.com/) 1.5.4, [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 1.4.4, [jsQR](https://github.com/cozmo/jsQR) 1.4.0.
