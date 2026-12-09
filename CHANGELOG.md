# Journal des versions — TeleCam (ex-CamVeille)

Toutes les versions sont publiées sur https://gregzero.github.io/CamVeille/ (branche `main`).

## 0.9.1 — 2026-12-09
- **Écran de la caméra qui ne s'assombrissait pas** : quand TeleCam passait en arrière-plan ou était fermé sur l'appareil qui regarde, la caméra se croyait encore regardée. Désormais, la vidéo est coupée dès que TeleCam passe en arrière-plan (sauf enregistrement « ici » en cours), et un **signal de présence** (toutes les 10 s) permet à la caméra d'oublier en 35 s un appareil disparu.
- **Profil d'énergie** en un toucher, appliqué et enregistré aussitôt : **Normal / Économie / Qualité max / Personnalisé** (les réglages détaillés ne sont modifiables qu'en « Personnalisé »).
- La caméra affiche **pourquoi son écran reste allumé** : « 1 appareil regarde en direct », « assombrissement désactivé », « assombrissement dans 42 s ».
- Icônes « Enreg. ici » et « Photo ici » : point rouge et appareil photo avec une flèche « vers cet appareil ».

## 0.9.0 — 2026-12-09
- **Accueil repensé** : les caméras toujours en haut (mosaïque + case « Ajouter »), **barre d'actions fixe** en bas (Ajouter, Partager, Réglages) et **tiroirs** qui montent par-dessus la mosaïque (fermeture d'un glissement vers le bas ou en touchant à côté).
- Tiroir **Ajouter** : scanner un QR code, phrase secrète, coller un lien, rejoindre un centre — chacun avec une ligne d'explication.
- Tiroir **Partager** : droits en deux boutons (Regarder seulement / Complet), invitation, appareils du centre avec leurs droits.
- **Pastilles d'état** sous le titre (centre, phrase active, membre d'un centre, alerte) qui ouvrent le tiroir correspondant.
- **Gérer** : retirer une caméra (✕) et **changer l'ordre** des vignettes (◀ ▶).

## 0.8.2 — 2026-12-09
- **Écran assombri** sur la caméra quand personne ne la regarde à distance et que personne ne touche son écran (après 30 s, 1 min ou 5 min, réglable dans 🔋 Énergie) : voile noir, aperçu coupé ; un toucher ou un appareil qui regarde rallume tout.
- « Couper la caméra quand elle ne sert à rien » s'applique aussi quand l'écran est assombri (plus seulement en mode discret).
- Le préréglage « Mode économie » assombrit l'écran après 1 min.

## 0.8.1 — 2026-12-09
- **Encoche et objectif** : l'application installée s'ouvre désormais avec la barre d'état d'Android (plus rien de caché sous l'objectif) ; le plein écran est réservé au **mode discret** et à la **vidéo en plein écran**. *Réinstaller l'icône une fois pour en profiter.*
- Marges automatiques (encoche en haut, barre de gestes en bas, côtés en paysage) sur toutes les pages, panneaux et indications sur la vidéo.
- Réglage manuel **« Marge en haut »** (Apparence) : Automatique, Petite, Moyenne, Grande — pour les téléphones ou navigateurs qui signalent mal l'encoche.
- Sortir du mode discret sur place quitte le plein écran ; à distance, il est conservé (il ne peut pas être rétabli sans toucher l'écran).

## 0.8.0 — 2026-12-09
- **Enregistrer sur la caméra** (galerie) : durée au choix — 30 s, 1 min, 2 min, 5 min, 10 min ou **jusqu'à l'arrêt** (30 min maximum) — ; temps écoulé et total affichés, bouton **Arrêter** ; dernier choix mémorisé.
- Indicateurs distincts dans le lecteur : **« ⏺ Ici · 0:42 »** (enregistrement sur cet appareil) et **« ⏺ Caméra · 0:42 / 2:00 »** (sur la caméra, toucher pour arrêter).
- Libellés clarifiés : « Enreg. ici » / « Photo ici » (barre du lecteur) et « Enregistrer sur la caméra » / « Photo sur la caméra » (galerie).
- Le mot « clip » est remplacé par « enregistrement » (détection, programmation, galerie).
- Icônes : la rotation prend les deux flèches en cercle, caméra avant / arrière avec deux téléphones (face et dos), « Reconnecter » avec la flèche unique, icônes « ici » dédiées.

## 0.7.0 — 2026-12-09
- **QR code plus lisible** : le nom de la caméra n'y figure plus (il arrive à la connexion), correction d'erreurs plus basse, affichage plus grand et bouton **« Agrandir le QR code »** (plein écran blanc). Grille de 37 × 37 au lieu de 41 × 41 (ou plus avec un nom accentué). Idem pour l'invitation du centre.
- **Batterie de la caméra** (Chrome, Edge, Samsung Internet… ; pas Firefox) : niveau et charge sur les vignettes, dans le lecteur et les réglages ; **alertes** « chargeur débranché », « en charge » et « batterie faible » (seuil réglable).
- **Énergie** (réglages de la caméra, aussi à distance) : qualité, images par seconde, débit maximal du direct, fréquence d'analyse du mouvement, **caméra coupée quand elle ne sert à rien** (réveil en 1 à 2 s quand on la regarde) ; préréglages « Mode économie » et « Qualité maximale ».
- **Réglages regroupés** : « 📹 Caméra « Salon » » (enregistrés sur la caméra) puis « 📱 Cet appareil » (apparence, connexions).

## 0.6.1 — 2026-12-09
- Barre du lecteur resserrée sur téléphone : les 10 boutons tiennent sur une ligne en taille normale.

## 0.6.0 — 2026-12-09
- **Centre** : un appareil qui regarde peut **partager toutes ses caméras** (« Inviter un appareil » : QR code ou lien valable 24 h, une seule fois ; ou phrase secrète). Le nouvel appareil reçoit le carnet complet et se synchronise ensuite (ajouts, renommages, retraits).
- **Droits par appareil** : chaque appareil invité reçoit de chaque caméra **sa propre clé**, « complet » ou « regarder seulement » (direct et consultation des médias, sans réglages, commandes ni suppression). Les droits sont **appliqués par la caméra elle-même**.
- **Révocation** : retirer un appareil du centre (ou changer ses droits) agit immédiatement sur les caméras allumées, et à leur prochaine connexion pour les autres.
- Sur chaque caméra, carte **« Accès à cette caméra »** : qui a accès, via quel centre, dernière visite ; changer les droits ou retirer un accès. « Nouvelle clé » retire désormais tous les accès.
- « Rejoindre un centre » (QR d'invitation ou phrase), « Synchroniser », « Quitter le centre ».
- Petits textes : les mots ne sont plus coupés au milieu.

## 0.5.1 — 2026-12-09
- **Appairage par phrase secrète** : l'appareil qui regarde peut activer une phrase permanente (générée, ex. `tigre-lune-riviere-4271`, ou choisie) ; une caméra la tape dans « Rejoindre un appareil qui regarde » et s'ajoute à son carnet, sans QR code.
- La phrase ne circule jamais : elle sert à calculer (SHA-256) une adresse de rendez-vous et une preuve. Majuscules, accents et séparateurs sont ignorés à la saisie.

## 0.5.0 — 2026-12-09
- **Plusieurs caméras** : chaque appareil qui regarde garde un **carnet de caméras** (les appairages existants sont repris automatiquement).
- **Accueil en mosaïque** : toutes les caméras en direct avec leur nom et leur état ; un toucher ouvre le lecteur, bouton « Caméras » pour revenir.
- **Vidéo à la demande** : dans le lecteur, seule la caméra affichée envoie sa vidéo (les autres restent connectées pour les alertes).
- Alertes de mouvement de **toutes** les caméras, avec leur nom ; la vignette concernée s'encadre en rouge.
- Ajouter une caméra (QR ou lien) sans perdre les autres ; « Gérer » pour retirer une caméra.
- Nom de l'appareil qui regarde (préparation du centre).
- Fichiers téléchargés nommés d'après la caméra : `telecam_Salon_2026-12-09_13-25-02.jpg`.
- Correctif : un lien d'appairage ouvert alors que TeleCam est déjà affiché est bien pris en compte.

## 0.4.0 — 2026-12-09
- L'application s'appelle désormais **TeleCam** (titre, application installée, fichiers téléchargés `telecam_…`).
- **Nom unique pour chaque caméra** : saisi sur la caméra (suggestions Salon, Entrée…), modifiable à distance dans ⚙, nom par défaut unique (« Caméra 4F2A »), intégré au QR code et affiché côté visionnage.
- Le terme « vieux téléphone » disparaît : une caméra peut être un téléphone ou un PC.
- Mode discret sur PC : plus de barre de défilement.
- Caméra suspendue par le système (session verrouillée, veille) : signalée côté visionnage, reprise automatique.

## 0.3.11 — 2026-12-09
- Icônes vectorielles, style et taille des boutons aussi sur le vieux téléphone (Démarrer, Mode discret, Médias, Surveillance, Copier, Partager, Nouvelle clé…) et dans les panneaux (médias, réglages, appairage).
- Réglages d'apparence disponibles en mode caméra (⚙ Surveillance → Apparence).

## 0.3.10 — 2026-12-09
- Icône « espion » (chapeau et lunettes) pour le mode discret.

## 0.3.9 — 2026-12-09
- Taille des boutons au choix : petite, normale, grande, très grande. La barre passe sur plusieurs lignes si besoin.

## 0.3.8 — 2026-12-09
- **Thèmes** : Auto (suit le système), Nuit, Noir OLED, Clair, Océan, Ambre nuit.
- **Styles de boutons** : pastilles rondes, lignes fines, icône + libellé, barre flottante sur la vidéo.
- Choix mémorisés par appareil (⚙ → Apparence).
- Icônes vectorielles à la place des emojis dans la barre de visionnage (rendu identique sur tous les appareils).
- Barre compacte sur petit écran.

## 0.3.7 — 2026-12-09
- Versions de la page et du vieux téléphone affichées dans ⚙ côté visionnage.

## 0.3.6 — 2026-12-09
- Mode caméra : le premier toucher passe en plein écran (heure, batterie et boutons Android masqués) et on y reste, même quand le mode discret est activé/désactivé à distance.
- Barres système en noir en mode caméra.

## 0.3.5 — 2026-12-09
- Instructions d'installation pour Firefox Android.

## 0.3.4 — 2026-12-09
- **Installable comme application** (manifeste, icônes, affichage plein écran) : plus de barre de navigateur.
- Bouton « Installer l'application » (Chrome) et explications.
- Un toucher sur l'écran noir force le plein écran dans le navigateur.

## 0.3.3 — 2026-12-08
- **Mise à jour automatique** : à la connexion, l'appareil le plus ancien se recharge sur la nouvelle version ; le vieux téléphone vérifie aussi toutes les 30 min (en attendant la fin d'un clip).
- Le mode discret est conservé après un rechargement.
- Aperçu de la zone de détection réduit (on peut faire défiler la page autour).
- *Cause du bug « mode discret à distance / suppression impossibles » : la page du vieux téléphone était restée sur une ancienne version.*

## 0.3.2 — 2026-12-08
- Bouton de **mode discret à distance**.
- Galerie : **filtre** (photos, vidéos, mouvement, programmés, manuels) et **sélection multiple** pour télécharger ou supprimer plusieurs médias.
- Miniatures gardées en mémoire entre deux affichages.

## 0.3.1 — 2026-12-08
- **Détection de mouvement** : sensibilité 1 à 10, zone à surveiller tracée au doigt (dans le sens de l'image affichée), photo et/ou clip prolongé tant que ça bouge (5 min max), pause entre deux déclenchements.
- Alerte « Mouvement détecté » dans la page de visionnage.

## 0.3.0 — 2026-12-08
- **Stockage** des photos et clips sur le vieux téléphone (espace privé du navigateur, OPFS), écriture des clips au fil de l'eau.
- **Programmation** photo/clip à intervalle régulier, **plage horaire**.
- Limites de stockage (taille maximale, durée de conservation) avec suppression automatique des plus anciens.
- **Réglages** partagés : sur le vieux téléphone ou à distance.
- **Galerie distante** : liste avec miniatures, lecture, téléchargement, suppression, photo/clip à la demande.
- Barre du lecteur simplifiée : Reconnecter, Scanner une autre caméra, Oublier et Changer de mode passent dans ⚙.

## 0.2.2 — 2026-12-08
- Rotation de l'image par quarts de tour (portrait / paysage), mémorisée par caméra et appliquée aux photos et enregistrements.

## 0.2.1 — 2026-12-08
- **Lecteur de QR code intégré** au mode visionnage (y compris avec la webcam d'un PC).
- Bouton pour scanner une autre caméra depuis le lecteur.

## 0.2.0 — 2026-12-08
- **Page unique** avec choix du mode (caméra / visionnage), mémorisé par appareil.
- `camera.html` redirige vers le mode caméra (appairages conservés).
- Plein écran sur iPhone.

## 0.1.0 — 2026-12-08
- Première version : `camera.html` (vieux téléphone) et `index.html` (visionnage).
- Vidéo en direct WebRTC pair-à-pair via PeerJS, clé secrète, appairage par QR code (une seule fois).
- Mode discret (écran noir + Wake Lock), changement de caméra, lampe, son.
- Enregistrement vidéo et photo côté visionnage.
