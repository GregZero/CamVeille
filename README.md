# CamVeille 0.1.0

Vieux téléphone Android → webcam discrète, visible depuis une page web (téléphone ou PC), sans serveur personnel.

- `camera.html` : à ouvrir sur le vieux téléphone (Chrome).
- `index.html` : page de visionnage (vidéo en direct, enregistrement, photo, changement de caméra, lampe, son).

Vidéo en pair-à-pair WebRTC, chiffrée de bout en bout. Le relais public PeerJS ne sert qu'à la mise en relation. Clé secrète exigée.

## Mise en ligne (GitHub Pages, HTTPS obligatoire pour la caméra)
1. Créer un dépôt, par exemple `CamVeille`, et y déposer les deux fichiers HTML.
2. Settings → Pages → Branch `main` / `root` → Save.
3. Adresse : `https://<compte>.github.io/CamVeille/`.

## Utilisation
1. Sur le vieux téléphone, ouvrir `…/camera.html`, toucher « Démarrer la caméra » et autoriser l'accès.
2. Scanner le QR code avec le téléphone qui regardera (une seule fois), ou copier le lien sur un PC.
3. Toucher « Mode discret » : écran noir, maintenu allumé.

## Réglages conseillés du vieux téléphone
- Branché sur secteur, luminosité au minimum.
- Options pour les développeurs → « Rester activé ».
- Batterie → pas d'optimisation pour Chrome.
- Épinglage d'écran sur Chrome.

## Limites v0.1
- L'enregistrement se fait sur l'appareil qui regarde, tant que sa page reste ouverte.
- Certains réseaux 4G nécessitent un relais TURN (celui de PeerJS est utilisé par défaut, sans garantie).
