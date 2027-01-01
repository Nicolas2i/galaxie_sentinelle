# Borne Lib

Application Android toute simple : elle prévient quand une borne de recharge suivie par une Sentinelle devient libre ou occupée.

- Alertes reçues par ntfy, sans compte et sans installer l'application ntfy
- Son et vibreur réglables séparément pour « libre » et « occupée »
- Heures silencieuses : afficher sans bruit, ou ne rien afficher
- L'état de chaque borne en couleur
- Deux widgets : une borne en couleur, ou la liste des bornes

## Installer

1. Télécharger [Borne-Lib_V1.0.2.apk](Borne-Lib_V1.0.2.apk) sur le téléphone (Android 8 ou plus récent), l'ouvrir et accepter l'installation.
2. Saisir le canal ntfy donné par la personne qui a la Sentinelle.
3. Autoriser les notifications et le fonctionnement sans restriction de batterie.

Les versions suivantes s'installent depuis l'application : Réglages, Mise à jour.

## Sentinelle nécessaire

L'état des bornes s'affiche tout de suite avec Sentinelle 1.8.0, sol 1.7.0, lite 1.9.0, lily 1.3.0, SOLR 1.0.2, ou plus récent. Avec une version plus ancienne, une borne n'apparaît qu'à sa première alerte.

## Fichiers

- `Borne-Lib_V1.0.2.apk` : l'application
- `Borne-Lib_V1.0.1.apk` : gardée pour le QR code de première installation, puis mise à jour depuis l'application
- `version.json` : lu par l'application pour savoir si une version plus récente existe

## Versions

- **1.0.2** (01/01/2027) : deux widgets
- **1.0.1** (01/01/2027) : première version publiée
