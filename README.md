# CamVeille 0.2.2

Vieux téléphone Android → webcam discrète, visible depuis une page web (téléphone ou PC), sans serveur personnel.

**Adresse :** https://gregzero.github.io/CamVeille/

Une seule page (`index.html`) avec deux modes, choisis à la première ouverture et mémorisés par appareil :
- **📹 Caméra** : le vieux téléphone filme (mode discret avec écran noir maintenu allumé).
- **👁 Visionnage** : vidéo en direct, enregistrement, photo, changement de caméra, lampe, son.

Vidéo en pair-à-pair WebRTC, chiffrée de bout en bout. Le relais public PeerJS ne sert qu'à la mise en relation. Clé secrète exigée.

## Utilisation
1. Sur le vieux téléphone, ouvrir l'adresse, choisir « Cet appareil est la caméra » et toucher « Démarrer ».
2. Appairer chaque appareil de visionnage **une seule fois** : scanner le QR code, ou utiliser « Partager » pour s'envoyer le lien et l'ouvrir sur le PC.
3. Toucher « Mode discret ».

## Réglages conseillés du vieux téléphone
- Branché sur secteur, luminosité au minimum.
- Options pour les développeurs → « Rester activé ».
- Batterie → pas d'optimisation pour le navigateur.
- Épinglage d'écran.

## Journal des versions
- **0.2.2** : bouton ⟳ de rotation de l'image par quarts de tour (portrait / paysage), mémorisé par caméra et appliqué aussi aux photos et aux enregistrements. Bouton de reconnexion devenu 🔌.
- **0.2.1** : lecteur de QR code intégré au mode visionnage (« 📷 Scanner le QR code », y compris avec la webcam d'un PC) ; bouton 🔗 pour scanner une autre caméra depuis le lecteur.
- **0.2.0** : une seule page avec choix du mode (caméra / visionnage). `camera.html` redirige vers le mode caméra (identifiant et clé conservés, appairages existants toujours valides). Plein écran sur iPhone.
- **0.1.0** : première version (deux pages séparées).

## Limites
- L'enregistrement se fait sur l'appareil qui regarde, tant que sa page reste ouverte.
- Certains réseaux 4G nécessitent un relais TURN (celui de PeerJS est utilisé par défaut, sans garantie).
