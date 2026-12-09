# Suivi du développement — TeleCam (ex-CamVeille)

*Mis à jour le 9 décembre 2026 — version 0.9.1*

## Historique des étapes

| Date | Versions | Étape |
|---|---|---|
| 08/12 soir | — | Étude : « sans serveur » impossible au sens strict (NAT) → relais public de mise en relation uniquement ; veille écran impossible en web → écran noir + Wake Lock, APK native plus tard. Vieux téléphone sous Android. |
| 08/12 | 0.1.0 | Deux pages (caméra / visionnage), PeerJS, clé secrète, QR code, enregistrement côté visionnage. Dépôt GitHub + GitHub Pages. |
| 08/12 | 0.2.0 – 0.2.2 | Page unique avec choix du mode, lecteur QR intégré, rotation portrait/paysage. |
| 08/12 | 0.3.0 – 0.3.1 | Stockage sur le vieux téléphone, programmation, plage horaire, galerie distante, détection de mouvement avec zone. ntfy écarté (rester sans service extérieur). |
| 08/12 | 0.3.2 – 0.3.3 | Mode discret à distance, sélection multiple ; mise à jour automatique après le bug de version. |
| 09/12 | 0.3.4 – 0.3.6 | Application installable, Firefox, plein écran conservé après un toucher. |
| 09/12 | 0.3.7 – 0.3.11 | Affichage des versions, thèmes, styles et tailles de boutons, icônes vectorielles partout, icône espion. |
| 09/12 après-midi | 0.4.0 | Nouveau nom **TeleCam** ; nom unique par caméra ; caméra sur PC (suspension, barre de défilement). |
| 09/12 | 0.5.0 – 0.5.1 | Plusieurs caméras (carnet, mosaïque, vidéo à la demande) ; phrase secrète permanente. |
| 09/12 | 0.6.0 – 0.6.1 | Centre, carnet partagé, droits par appareil, révocation ; barre du lecteur resserrée. |
| 09/12 | 0.7.0 | Dépôt renommé **GregZero/TeleCam** ; QR plus lisible ; batterie ; économie d'énergie réglable ; réglages regroupés. |
| 09/12 fin d'après-midi | 0.8.0 – 0.9.0 | Enregistrements sur la caméra avec durée, ici / caméra, icônes ; encoche ; écran assombri ; accueil avec tiroirs. |

## Tests réalisés

Tests automatisés dans un Chrome sans interface (Playwright), avec une caméra simulée :
- Démarrage caméra, photo, clip (MP4/WebM), détection de mouvement, galerie locale, réglages.
- **Deux appareils simulés reliés** (canal de messages entre deux pages) : liste des médias à distance, suppression unitaire et par lot, mode discret activé/désactivé à distance, affichage des versions.
- Sélection multiple : téléchargement groupé (4/4) et suppression groupée.
- Captures d'écran des thèmes, styles et tailles sur un écran de 390–400 px.
- **0.8 / 0.9** : enregistrement sur la caméra « jusqu'à l'arrêt » puis arrêt depuis l'indicateur du lecteur, enregistrement de 30 s (affichage 0:02 / 0:30), indicateurs « Ici » et « Caméra » simultanés ; marge du haut appliquée (lecteur, accueil, panneaux) ; écran assombri après le délai, rallumé par un toucher ou un appareil qui regarde, caméra mise en veille pendant l'assombrissement ; tiroirs, pastilles, adhésion au centre depuis le tiroir, réordonnancement des caméras.
- **0.7** : QR de 37 × 37 au lieu de 41 × 41, batterie affichée (vignette, lecteur, réglages), préréglage « économie » appliqué à distance (480p, 10 images/s effectives sur la caméra), mise en veille de la caméra en mode discret puis réveil à la connexion d'un appareil, photo pendant la veille.
- **0.5 / 0.6** : deux caméras (« Salon », « Garage »), un centre et deux appareils membres simulés dans le même navigateur (stockage séparé par page) : mosaïque, vidéo à la demande (une seule caméra émet dans le lecteur), renommage propagé, retrait d'une caméra, reprise d'un ancien appairage, phrase secrète (majuscules et espaces tolérés), invitation par QR (droits « regarder seulement » appliqués : suppression refusée par la caméra), passage en « complet », retrait d'un membre (clé supprimée sur la caméra, carnet du membre vidé à la synchro), adhésion par phrase.

Tests réels (Greg) :
- Vidéo en direct, appairage, galerie à distance : ✅
- Mode discret à distance et suppression : ✅ après rechargement de la page du vieux téléphone (0.3.3)
- Mode discret sans barre : installation sous **Firefox Android** + un toucher → ✅ « fonctionne assez bien » (0.3.6)
- Caméra sur **PC Windows / Chrome** : mode discret ✅ (barre de défilement corrigée en 0.4.0) ; après verrouillage de session, l'image revient seule au déverrouillage ✅

## Bugs rencontrés et solutions

| Version | Problème | Cause | Solution |
|---|---|---|---|
| 0.3.0 | Démarrage caméra bloqué si le QR code ne se charge pas | Exception dans l'affichage du QR | Protégé : lien affiché à la place (0.3.1) |
| 0.3.2 | Mode discret à distance et suppression sans effet | Page du vieux téléphone restée en 0.3.1 | Mise à jour automatique par comparaison de versions (0.3.3) |
| 0.3.2 | Aperçu de la zone trop grand, défilement impossible | Zone pleine largeur captant le toucher | Taille limitée à 40 % de la hauteur d'écran (0.3.3) |
| 0.3.3 | Barre du navigateur visible en mode discret | Plein écran refusé sans geste de l'utilisateur | Application installable (0.3.4) |
| 0.3.4 | Heure, batterie et boutons Android visibles | Firefox ouvre l'application sans plein écran système | Premier toucher = plein écran conservé (0.3.6) |
| 0.3.10 | Icône du mode discret ressemblant à une voiture | Dessin trop arrondi | Redessinée (chapeau + lunettes) avant publication |
| 0.3.11 | Barre de défilement visible en mode discret sur PC | Page caméra plus haute que l'écran | Défilement bloqué en mode discret (0.4.0) |
| 0.5.0 | Deuxième lien d'appairage ignoré si TeleCam déjà ouvert | Seul le « # » de l'adresse change, pas de rechargement | Écoute du changement d'adresse (avant publication) |
| 0.6.0 | Mots coupés au milieu dans les petits textes | Règle de césure trop agressive | Césure seulement si nécessaire (avant publication) |
| 0.6.0 | Barre du lecteur sur deux lignes | Bouton « Caméras » ajouté | Boutons resserrés sur téléphone (0.6.1) |
| 0.6.1 | QR code plus difficile à lire | Nom de la caméra ajouté au lien (grille 41 × 41 ou plus) | Lien raccourci, correction basse, affichage agrandi (0.7.0) |
| 0.7.0 | Photo demandée pendant la veille de la caméra refusée | Image pas encore prête au réveil | Attente de l'image (avant publication) |
| 0.7.0 | Durée d'un « clip » lancé à distance inconnue | Durée de la programmation utilisée en silence | Choix explicite de la durée ou arrêt manuel (0.8.0) |
| 0.9.0 | Écran de la caméra jamais assombri malgré le mode économie | Visionneur resté connecté en arrière-plan ou fermé sans prévenir (« fantôme ») | Vidéo coupée en arrière-plan, signal de présence, raison affichée sur la caméra (0.9.1) |
| 0.9.0 | Icônes « ici » évoquant le téléphone distant | Contour de téléphone | Point rouge / appareil photo + flèche « vers moi » (0.9.1) |
| 0.7.0 | Titre, version et bouton ← cachés par l'objectif (Samsung, Oppo ; Chrome et Firefox ; icône installée) | Application installée en plein écran total | Plein écran limité au mode discret, marges automatiques, réglage manuel (0.8.1) |
| 0.6.x | Webcam coupée pendant le verrouillage de session (PC) | Comportement de Windows | Signalé, reprise automatique ; documentation : écran éteint sans verrouillage |

## À faire / feuille de route

| Priorité | Évolution | Statut |
|---|---|---|
| — | Nom unique par caméra, plusieurs caméras, phrase secrète, centre, droits et révocation | ✅ Fait (0.4.0 → 0.6.0) |
| Haute | Tests réels du multi-caméras et du centre (Greg) | À faire |
| Moyenne | **Application Android native** pour la partie caméra : écran réellement éteint, démarrage automatique, Galerie Android, même protocole | Prévue |
| Moyenne | Conversion des WebM en MP4 au téléchargement | Optionnelle |
| Basse | Pré-enregistrement de quelques secondes **avant** le mouvement | Idée |
| Basse | Couleur ou icône par caméra dans la mosaïque | Proposée, non décidée |
| — | Notifications page fermée via ntfy | **Écarté** (pas de service extérieur) |

## Décisions
- Nom du projet : **CamVeille** validé le 09/12 au matin, puis renommé **TeleCam** le 09/12 après-midi (dépôt à renommer par Greg → `gregzero.github.io/TeleCam/`).
- Plus de « vieux téléphone » : une caméra peut être un téléphone ou un PC, identifiée par son nom.
- Phrase secrète **permanente** (pas de fenêtre limitée), générée et modifiable.
- Centre et droits regroupés dans la 0.6.0 pour éviter de refaire la distribution des clés.
- Adhésion par phrase : droits « regarder seulement » par défaut (réglable).

## Questions ouvertes
- Couleur ou icône par caméra : à décider.
