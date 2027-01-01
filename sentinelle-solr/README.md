# Sentinelle SOLR

Programme pour la carte ESP32-2432S028 (écran tactile de 2,8 pouces) : bornes de recharge et routeur solaire F1ATB.

- État des bornes suivies, avec alertes par ntfy ou SMS Free Mobile
- Mesures du routeur solaire, seulement lues : aucun ordre ne lui est envoyé
- Mises à jour depuis l'écran

## Mettre à jour

L'appareil cherche une nouvelle version une fois par jour. Une icône bleue apparaît alors près du Wi-Fi : la toucher, puis « Installer », et garder le doigt 3 secondes sur le rond.

## Fichiers

- `Sentinelle-SolR_V1.0.4.ino.bin` : le programme, sans mot de passe ni réglage personnel
- `version.json` : lu par l'appareil pour savoir si une version plus récente existe

## Versions

- **1.0.4** (01/01/2027) : le QR code ne clignote plus
- **1.0.3** (01/01/2027) : QR code à l'écran pour installer l'application Borne Lib
- **1.0.2** (01/01/2027) : état des bornes envoyé à Borne Lib et Sentinelle Guard, nom SOLR en majuscules
- **1.0.1** (01/01/2027) : essai de la mise à jour depuis l'écran
