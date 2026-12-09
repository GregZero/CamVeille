# Cahier des charges — TeleCam (ex-CamVeille)

*Version du document : 0.9.0 — 9 décembre 2026*

## 1. Contexte et objectif

Réutiliser de **vieux téléphones ou des PC** comme **caméras de surveillance discrètes** (écran noir), consultable à distance depuis **un autre téléphone ou une page web sur PC**, **sans serveur personnel**, avec une simple connexion Internet en Wi-Fi.

## 2. Périmètre

| Élément | Description |
|---|---|
| Appareil caméra | Vieux téléphone Android ou PC, navigateur récent (Firefox, Chrome, Edge), branché sur secteur |
| Appareil de visionnage | Téléphone (Android, iPhone) ou PC, n'importe quel navigateur récent |
| Hébergement | Page statique sur GitHub Pages (HTTPS obligatoire pour la caméra) |
| Livrable principal | Une seule page web, installable comme application |

## 3. Exigences fonctionnelles

### 3.1 Choix du rôle et appairage
- **F1** — Une page unique ; à la première ouverture, choix « caméra » ou « visionnage », mémorisé par appareil et modifiable.
- **F2** — Le vieux téléphone génère un **identifiant fixe** et une **clé secrète** aléatoire.
- **F3** — Appairage **une seule fois par appareil** : QR code affiché sur le vieux téléphone, scanné par l'appareil photo ou par le lecteur intégré à la page (webcam de PC comprise), ou lien partagé/collé.
- **F4** — « Nouvelle clé » révoque tous les visionneurs.
- **F5** — Partager l'accès depuis un appareil qui regarde vers un autre : couvert par le **centre** (§ 3.8).

### 3.2 Mode caméra (téléphone ou PC)
- **F6** — Caméra avant/arrière, qualité 480p/720p/1080p, micro optionnel.
- **F7** — **Mode discret** : écran noir maintenu allumé, aperçu local coupé (économie), activable sur place ou à distance ; plein écran après un toucher, conservé ensuite.
- **F8** — Reconnexion automatique au relais et à la caméra (perte réseau, caméra interrompue).
- **F9** — Reprise automatique au rechargement (caméra et mode discret).

### 3.3 Mode visionnage
- **F10** — Vidéo en direct, son (si micro), indicateur de connexion.
- **F11** — Commandes à distance : changer de caméra, lampe, mode discret.
- **F12** — Enregistrement vidéo et photo **sur l'appareil qui regarde**, téléchargés en fichiers horodatés.
- **F13** — Rotation de l'image par quarts de tour, mémorisée par caméra, appliquée aux photos et enregistrements.
- **F14** — Plein écran.

### 3.4 Surveillance et stockage sur le vieux téléphone
- **F15** — Stockage local des photos (JPEG) et clips (MP4 ou WebM selon le navigateur).
- **F16** — **Programmation** : photo et/ou clip toutes les N minutes, durée du clip réglable.
- **F17** — **Détection de mouvement** : sensibilité 1–10, zone rectangulaire tracée sur l'image, actions photo et/ou clip, clip prolongé tant que ça bouge (5 min max), pause minimale entre deux déclenchements, alerte dans la page de visionnage.
- **F18** — **Plage horaire** optionnelle (passage de minuit géré) pour la détection et la programmation.
- **F19** — Limites de stockage : taille maximale et durée de conservation, suppression automatique des plus anciens.
- **F20** — Réglages modifiables **sur le vieux téléphone ou à distance**, enregistrés sur le vieux téléphone.

### 3.5 Galerie
- **F21** — Liste des médias avec miniatures, date, déclencheur (manuel, programmé, mouvement), taille, espace utilisé et disponible.
- **F22** — Voir, télécharger, supprimer un média ; photo ou clip à la demande.
- **F23** — Filtre par type ou déclencheur ; **sélection multiple** pour télécharger ou supprimer en lot.

### 3.6 Apparence
- **F24** — Thèmes : Auto, Nuit, Noir OLED, Clair, Océan, Ambre nuit.
- **F25** — Styles de boutons : pastilles rondes, lignes fines, icône + libellé, barre flottante.
- **F26** — Tailles de boutons : petite, normale, grande, très grande.
- **F27** — Choix mémorisés par appareil, valables sur les deux modes ; icônes vectorielles identiques sur tous les appareils.

### 3.7 Identification et plusieurs caméras
- **F31** — Chaque caméra a un **nom** choisi au démarrage (suggestions), modifiable sur place ou à distance ; nom par défaut unique dérivé de l'identifiant. Le nom figure dans le QR code, l'interface, les alertes et les noms de fichiers.
- **F32** — L'appareil qui regarde tient un **carnet de caméras** ; accueil en **mosaïque** (direct, nom, état), lecteur pour une caméra, retour à la mosaïque.
- **F33** — **Vidéo à la demande** : seule la caméra affichée envoie sa vidéo ; les autres restent connectées pour les alertes.
- **F34** — **Phrase secrète permanente** sur l'appareil qui regarde (générée ou choisie) : une caméra la tape pour rejoindre son carnet, sans QR code.
- **F35** — Caméra PC : suspension par le système (verrouillage, veille) signalée au visionnage, reprise automatique ; mode discret sans barre de défilement.

### 3.8 Centre et droits
- **F36** — Un appareil qui regarde peut devenir **centre** : il invite d'autres appareils (QR / lien valable 24 h à usage unique, ou phrase secrète) qui reçoivent **toutes ses caméras**.
- **F37** — Chaque appareil invité reçoit de chaque caméra **sa propre clé**, avec des droits **complet** ou **regarder seulement** (direct et consultation des médias). Les droits sont **appliqués par la caméra**.
- **F38** — **Révocation** et changement de droits depuis le centre : immédiats sur les caméras allumées, différés pour les autres ; synchronisation du carnet des membres (ajouts, renommages, retraits).
- **F39** — Sur chaque caméra, liste **« Accès à cette caméra »** : appareils autorisés, centre d'origine, dernière visite, droits modifiables, retrait. « Nouvelle clé » retire tous les accès.

### 3.9 Énergie, batterie et lisibilité
- **F40** — QR codes courts (sans nom, correction d'erreurs basse), affichés en grand, avec mode plein écran.
- **F41** — Niveau et charge de la batterie de la caméra affichés à distance quand le navigateur le permet ; alertes chargeur débranché / en charge / batterie faible (seuil réglable).
- **F42** — Réglages d'énergie de la caméra (sur place ou à distance) : qualité, images par seconde, débit maximal du direct, fréquence d'analyse du mouvement, mise en veille de la caméra quand elle ne sert à rien, préréglages.
- **F43** — Panneau de réglages en deux groupes : la caméra (réglages enregistrés sur elle) et cet appareil (réglages locaux).

### 3.10 Enregistrements, affichage et ergonomie
- **F44** — Enregistrement sur la caméra lancé à distance : durée au choix (30 s, 1, 2, 5, 10 min) ou jusqu'à l'arrêt (30 min max), temps écoulé / total affiché, arrêt à distance ; jamais raccourci par une détection en cours.
- **F45** — Distinction claire « ici » (appareil qui regarde) / « sur la caméra » : libellés, icônes et indicateurs séparés (« ⏺ Ici », « ⏺ Caméra »). Le mot « clip » est remplacé par « enregistrement ».
- **F46** — Encoche et objectif : plein écran seulement en mode discret et en vidéo plein écran ; marges automatiques (haut, bas, côtés) ; réglage manuel de la marge du haut.
- **F47** — Écran de la caméra assombri (voile, aperçu coupé) quand personne ne regarde ni ne le touche, délai réglable.
- **F48** — Accueil du visionnage : mosaïque en haut avec case « Ajouter », barre Ajouter / Partager / Réglages, tiroirs, pastilles d'état, mode « Gérer » (retrait, ordre des caméras).
- **F49** — Icônes : rotation (deux flèches en cercle), caméra avant / arrière (deux téléphones, face et dos), « Reconnecter » (flèche unique).

### 3.11 Maintenance
- **F28** — Mise à jour automatique : comparaison des versions à la connexion, rechargement de l'appareil le plus ancien, vérification périodique (30 min) sur le vieux téléphone, sans couper un clip en cours.
- **F29** — Versions des deux appareils affichées côté visionnage.
- **F30** — Installation comme application (manifeste, icônes, affichage plein écran).

## 4. Exigences non fonctionnelles

- **NF1 — Sans serveur personnel** : uniquement un hébergement statique et un relais public de mise en relation (PeerJS) ; aucun service de notification extérieur (ntfy écarté à la demande).
- **NF2 — Confidentialité** : flux et données chiffrés de bout en bout (WebRTC DTLS-SRTP) ; médias stockés uniquement sur le vieux téléphone ; clé secrète exigée.
- **NF3 — Légèreté** : adapté à un vieux téléphone (détection sur image 64×48, clips écrits au fil de l'eau sans les garder en mémoire, miniatures chargées une par une).
- **NF4 — Compatibilité** : caméra sur Chrome/Firefox Android récents ; visionnage sur tout navigateur récent.
- **NF5 — Robustesse** : reconnexions automatiques, délais d'attente sur les requêtes, garde-fous contre les boucles de mise à jour.
- **NF6 — Ergonomie** : interface en français, utilisable au pouce, lisible de nuit (thème Ambre).

## 5. Architecture technique

- **Une page** `index.html` (HTML + CSS + JavaScript, sans framework).
- **PeerJS 1.5.4** : signalisation WebRTC via le serveur public `0.peerjs.com`, STUN Google, TURN PeerJS par défaut. Un seul « Peer » par appareil qui regarde (identifiant fixe, joignable par ses membres), plus un « Peer » de rendez-vous pour la phrase secrète.
- **Web Crypto (SHA-256)** pour la phrase secrète.
- **qrcode-generator 1.4.4** (affichage du QR code), **BarcodeDetector** du navigateur ou **jsQR 1.4.0** chargé à la demande (lecture).
- **OPFS** (Origin Private File System) pour le stockage des médias, `localStorage` pour les réglages.
- **MediaRecorder** pour les clips et enregistrements ; **Wake Lock** et **Fullscreen API** pour le mode discret.

### Protocole entre les appareils (canal de données)
| Message | Sens | Rôle |
|---|---|---|
| `auth {k, v, media, dev}` | visionneur → caméra | clé, version, vidéo souhaitée, nom de l'appareil |
| `ok {v, name, role, facing, audio, stealth, suspended}` / `denied` | caméra → visionneur | acceptation (avec droits) ou refus |
| `switch`, `torch`, `stealth {on}` *(complet)*, `recall`, `media {on}` | visionneur → caméra | commandes, vidéo à la demande |
| `info {...}`, `event {kind: motion\|media}`, `updating {v}` | caméra → visionneur | état (nom, droits, suspension…), alertes, mise à jour |
| `req {rid, op, args}` | visionneur → caméra | `list`, `thumb`, `get`, `cfg_get` ; *complet :* `cfg_set`, `del`, `capture`, `key_add`, `key_set`, `key_del` |
| `res {rid, ok, data}`, `chunk {rid, data}` | caméra → visionneur | réponses, fichiers par morceaux de 48 Ko |
| `join {proof, id, k, n}` → `joined` | caméra → appareil (rendez-vous de la phrase) | appairage par phrase secrète |
| `member-join {proof}` → `hub-invite {hub, t}` | appareil → centre (rendez-vous) | adhésion au centre par phrase |
| `hub-join {token, mid, dev}` → `hub-welcome {mk, cams, role}` | membre → centre | adhésion par invitation |
| `hub-sync {mid, mk}` → `hub-carnet {cams, role}` / `hub-denied` ; `hub-leave` | membre → centre | synchronisation, départ |

## 6. Hors périmètre (pour l'instant)
- Écran réellement éteint, démarrage au boot, enregistrement dans la Galerie Android → **application Android native** (évolution prévue).
- Notifications quand la page de visionnage est fermée (nécessite un service extérieur).
- Relais de la vidéo par le centre (chaque appareil se connecte directement aux caméras).
- Stockage dans le cloud.

## 7. Cadre légal
Usage domestique. Filmer une personne à son insu dans un lieu privé est interdit (article 226-1 du code pénal) : les personnes susceptibles d'être filmées doivent être informées.
