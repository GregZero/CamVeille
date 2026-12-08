# CamVeille 0.3.11

Vieux téléphone Android → webcam discrète, visible depuis une page web (téléphone ou PC), sans serveur personnel.

**Adresse :** https://gregzero.github.io/CamVeille/

Une seule page (`index.html`) avec deux modes, choisis à la première ouverture et mémorisés par appareil :
- **📹 Caméra** : le vieux téléphone filme (mode discret avec écran noir maintenu allumé).
- **👁 Visionnage** : vidéo en direct, enregistrement, photo, changement de caméra, lampe, son, rotation, médias et réglages à distance.

## Surveillance (sur le vieux téléphone, réglable sur place ou à distance)
- **Détection de mouvement** : sensibilité, zone surveillée (rectangle tracé sur l'image), photo et/ou clip prolongé tant que ça bouge, pause entre deux déclenchements.
- **Programmation** : une photo et/ou un clip à intervalle régulier.
- **Plage horaire** optionnelle (ex. 22:00 → 07:00).
- **Stockage** dans l'espace privé du navigateur, avec taille maximale et durée de conservation (les plus anciens sont supprimés).
- **Galerie** (🗂) : liste avec miniatures, lecture, téléchargement, suppression, photo/clip à la demande. Transfert direct et chiffré entre les deux appareils.

Vidéo en pair-à-pair WebRTC, chiffrée de bout en bout. Le relais public PeerJS ne sert qu'à la mise en relation. Clé secrète exigée.

## Utilisation
1. Sur le vieux téléphone, ouvrir l'adresse, choisir « Cet appareil est la caméra » et toucher « Démarrer ».
2. Appairer chaque appareil de visionnage **une seule fois** : scanner le QR code, ou utiliser « Partager » pour s'envoyer le lien et l'ouvrir sur le PC.
3. Toucher « Mode discret ».
4. Recommandé : installer CamVeille comme application (bouton « 📲 Installer » ou menu ⋮ → « Installer l'application ») et la lancer depuis son icône : plus de barre de navigateur.

## Réglages conseillés du vieux téléphone
- Branché sur secteur, luminosité au minimum.
- Options pour les développeurs → « Rester activé ».
- Batterie → pas d'optimisation pour le navigateur.
- Épinglage d'écran.

## Journal des versions
- **0.3.11** : icônes, style et taille des boutons aussi sur le vieux téléphone et dans les panneaux (médias, réglages, appairage).
- **0.3.10** : icône « espion » pour le mode discret.
- **0.3.9** : taille des boutons au choix (petite, normale, grande, très grande — la barre passe sur plusieurs lignes si besoin).
- **0.3.8** : thèmes (Auto, Nuit, Noir OLED, Clair, Océan, Ambre nuit) et styles de boutons (pastilles rondes, lignes fines, icône + libellé, barre flottante), au choix dans ⚙ → Apparence, mémorisés par appareil ; icônes vectorielles à la place des emojis dans la barre.
- **0.3.7** : versions de la page et du vieux téléphone affichées dans ⚙ côté visionnage.
- **0.3.6** : mode caméra — le premier toucher sur l'écran passe en plein écran (heure, batterie et boutons Android masqués) et on y reste, y compris quand le mode discret est activé/désactivé à distance ; barres système en noir.
- **0.3.5** : instructions d'installation pour Firefox Android.
- **0.3.4** : installable comme application (icône, plein écran sans barre de navigateur, même quand le mode discret est activé à distance) ; un toucher sur l'écran noir force le plein écran dans le navigateur.
- **0.3.3** : mise à jour automatique — à la connexion, l'appareil le plus ancien se recharge sur la nouvelle version ; le vieux téléphone vérifie aussi toutes les 30 min (en attendant la fin d'un clip) et reprend le mode discret après rechargement. Aperçu de la zone de détection réduit (on peut faire défiler autour).
- **0.3.2** : bouton 🌑 pour activer/désactiver à distance le mode discret du vieux téléphone ; galerie avec filtre (photos, vidéos, mouvement, programmés, manuels) et sélection multiple pour télécharger ou supprimer plusieurs médias d'un coup.
- **0.3.1** : détection de mouvement (sensibilité, zone, photo/clip, pause, clip prolongé tant que ça bouge) ; alerte dans la page de visionnage.
- **0.3.0** : stockage des médias sur le vieux téléphone, programmation photo/clip, plage horaire, réglages partagés (sur place ou à distance), galerie distante. Barre du lecteur simplifiée : 🔌 🔗 ✕ ⇄ passent dans ⚙.
- **0.2.2** : bouton ⟳ de rotation de l'image par quarts de tour (portrait / paysage), mémorisé par caméra et appliqué aussi aux photos et aux enregistrements. Bouton de reconnexion devenu 🔌.
- **0.2.1** : lecteur de QR code intégré au mode visionnage (« 📷 Scanner le QR code », y compris avec la webcam d'un PC) ; bouton 🔗 pour scanner une autre caméra depuis le lecteur.
- **0.2.0** : une seule page avec choix du mode (caméra / visionnage). `camera.html` redirige vers le mode caméra (identifiant et clé conservés, appairages existants toujours valides). Plein écran sur iPhone.
- **0.1.0** : première version (deux pages séparées).

## Limites
- La surveillance ne tourne que tant que la page caméra est ouverte (l'APK native lèvera cette limite).
- Les médias du vieux téléphone ne sont pas visibles dans sa Galerie : on les consulte et télécharge depuis la page.
- Certains réseaux 4G nécessitent un relais TURN (celui de PeerJS est utilisé par défaut, sans garantie).
