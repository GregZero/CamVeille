# Cahier des charges — CamVeille

*Version du document : 0.3.11 — 9 décembre 2026*

## 1. Contexte et objectif

Réutiliser un **vieux téléphone Android** comme **caméra de surveillance discrète** (écran noir), consultable à distance depuis **un autre téléphone ou une page web sur PC**, **sans serveur personnel**, avec une simple connexion Internet en Wi-Fi.

## 2. Périmètre

| Élément | Description |
|---|---|
| Appareil caméra | Vieux téléphone Android, navigateur récent (Firefox ou Chrome), branché sur secteur |
| Appareil de visionnage | Téléphone (Android, iPhone) ou PC, n'importe quel navigateur récent |
| Hébergement | Page statique sur GitHub Pages (HTTPS obligatoire pour la caméra) |
| Livrable principal | Une seule page web, installable comme application |

## 3. Exigences fonctionnelles

### 3.1 Choix du rôle et appairage
- **F1** — Une page unique ; à la première ouverture, choix « caméra » ou « visionnage », mémorisé par appareil et modifiable.
- **F2** — Le vieux téléphone génère un **identifiant fixe** et une **clé secrète** aléatoire.
- **F3** — Appairage **une seule fois par appareil** : QR code affiché sur le vieux téléphone, scanné par l'appareil photo ou par le lecteur intégré à la page (webcam de PC comprise), ou lien partagé/collé.
- **F4** — « Nouvelle clé » révoque tous les visionneurs.
- **F5** — *(à venir)* Exporter / partager le lien d'appairage depuis un appareil qui regarde vers un autre (QR, partage, copie).

### 3.2 Mode caméra (vieux téléphone)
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

### 3.7 Maintenance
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
- **PeerJS 1.5.4** : signalisation WebRTC via le serveur public `0.peerjs.com`, STUN Google, TURN PeerJS par défaut.
- **qrcode-generator 1.4.4** (affichage du QR code), **BarcodeDetector** du navigateur ou **jsQR 1.4.0** chargé à la demande (lecture).
- **OPFS** (Origin Private File System) pour le stockage des médias, `localStorage` pour les réglages.
- **MediaRecorder** pour les clips et enregistrements ; **Wake Lock** et **Fullscreen API** pour le mode discret.

### Protocole entre les appareils (canal de données)
| Message | Sens | Rôle |
|---|---|---|
| `auth {k, v}` | visionneur → caméra | clé secrète + version du visionneur |
| `ok {v, facing, audio, stealth}` / `denied` | caméra → visionneur | acceptation ou refus |
| `switch`, `torch`, `stealth {on}`, `recall` | visionneur → caméra | commandes |
| `info {...}`, `event {kind: motion\|media}`, `updating {v}` | caméra → visionneur | état, alertes, mise à jour |
| `req {rid, op, args}` | visionneur → caméra | `cfg_get`, `cfg_set`, `list`, `thumb`, `get`, `del`, `capture` |
| `res {rid, ok, data}`, `chunk {rid, data}` | caméra → visionneur | réponses, fichiers par morceaux de 48 Ko |

## 6. Hors périmètre (pour l'instant)
- Écran réellement éteint, démarrage au boot, enregistrement dans la Galerie Android → **application Android native** (évolution prévue).
- Notifications quand la page de visionnage est fermée (nécessite un service extérieur).
- Stockage dans le cloud.

## 7. Cadre légal
Usage domestique. Filmer une personne à son insu dans un lieu privé est interdit (article 226-1 du code pénal) : les personnes susceptibles d'être filmées doivent être informées.
