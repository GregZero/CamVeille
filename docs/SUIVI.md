# Suivi du développement — CamVeille

*Mis à jour le 9 décembre 2026 — version 0.3.11*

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

## Tests réalisés

Tests automatisés dans un Chrome sans interface (Playwright), avec une caméra simulée :
- Démarrage caméra, photo, clip (MP4/WebM), détection de mouvement, galerie locale, réglages.
- **Deux appareils simulés reliés** (canal de messages entre deux pages) : liste des médias à distance, suppression unitaire et par lot, mode discret activé/désactivé à distance, affichage des versions.
- Sélection multiple : téléchargement groupé (4/4) et suppression groupée.
- Captures d'écran des thèmes, styles et tailles sur un écran de 390–400 px.

Tests réels (Greg) :
- Vidéo en direct, appairage, galerie à distance : ✅
- Mode discret à distance et suppression : ✅ après rechargement de la page du vieux téléphone (0.3.3)
- Mode discret sans barre : installation sous **Firefox Android** + un toucher → ✅ « fonctionne assez bien » (0.3.6)

## Bugs rencontrés et solutions

| Version | Problème | Cause | Solution |
|---|---|---|---|
| 0.3.0 | Démarrage caméra bloqué si le QR code ne se charge pas | Exception dans l'affichage du QR | Protégé : lien affiché à la place (0.3.1) |
| 0.3.2 | Mode discret à distance et suppression sans effet | Page du vieux téléphone restée en 0.3.1 | Mise à jour automatique par comparaison de versions (0.3.3) |
| 0.3.2 | Aperçu de la zone trop grand, défilement impossible | Zone pleine largeur captant le toucher | Taille limitée à 40 % de la hauteur d'écran (0.3.3) |
| 0.3.3 | Barre du navigateur visible en mode discret | Plein écran refusé sans geste de l'utilisateur | Application installable (0.3.4) |
| 0.3.4 | Heure, batterie et boutons Android visibles | Firefox ouvre l'application sans plein écran système | Premier toucher = plein écran conservé (0.3.6) |
| 0.3.10 | Icône du mode discret ressemblant à une voiture | Dessin trop arrondi | Redessinée (chapeau + lunettes) avant publication |

## À faire / feuille de route

| Priorité | Évolution | Statut |
|---|---|---|
| Haute | **Gérer plusieurs vieux téléphones** depuis un même visionnage (liste des caméras, passage de l'une à l'autre) | Demandé, prévu dans une prochaine version |
| Haute | **Partager le lien d'appairage depuis un appareil qui regarde** vers un autre (afficher le QR, Partager, Copier) | Demandé, prévu pour la prochaine version |
| Haute | Décider des **accès séparés par appareil** (révocables un par un) et d'un accès « regarder seulement » | À discuter avec le partage de lien |
| Moyenne | **Application Android native** pour la partie caméra : écran réellement éteint, démarrage automatique, Galerie Android, même protocole que la page | Prévue après validation de la version web |
| Moyenne | Conversion des WebM en MP4 au téléchargement | Optionnelle |
| Basse | Quelques secondes **avant** le mouvement dans les clips (pré-enregistrement) | Idée |
| — | Notifications page fermée via ntfy | **Écarté** (pas de service extérieur) |

## Décisions
- Nom du projet : **CamVeille**, validé le 09/12.
- Plusieurs vieux téléphones : à gérer dans une prochaine version (09/12).

## Questions ouvertes
- Accès par appareil et accès « regarder seulement » : à trancher avec le partage du lien.
- Présentation des caméras multiples : liste, mosaïque, ou les deux.
