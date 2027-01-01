# Sentinelle Santé

Application Android pour suivre sa tension avec un tensiomètre Omron X2 Connect (HEM-7188T1-LEO), sans compte.

- Mesures reçues en Bluetooth et gardées sur le téléphone, sans cloud
- Copie sur un PC Windows par le Wi-Fi de la maison, si on l'active
- Séries matin, midi et soir sur plusieurs jours, avec rappels
- Une page par série, à imprimer ou à partager en PDF, avec un aperçu
- Plusieurs personnes, choix du bras, notes, saisie à la main, export CSV

Modes d'emploi : [sur le téléphone](AIDE_Pixel.md), [sur le PC](AIDE_PC.md). Ils sont aussi dans les applications, page « Aide ».

L'application ne donne ni diagnostic ni avis médical. Elle n'est ni faite ni approuvée par Omron.

## Installer

Télécharger [Sentinelle-Sante_V1.8.0.apk](Sentinelle-Sante_V1.8.0.apk) sur le téléphone (Android 13 ou plus récent), l'ouvrir et accepter l'installation.
Les versions suivantes s'installent depuis l'application : Réglages, Application.

L'accès à Internet sert seulement à lire les mises à jour dans ce dossier. Les mesures ne sont jamais envoyées sur Internet.

## Sur le PC (facultatif)

[Sentinelle-Sante_PC_V2.2.0.exe](Sentinelle-Sante_PC_V2.2.0.exe) affiche les relevés et les séries en grand, les imprime et les exporte en PDF ou CSV. Vraie application Windows 10 ou 11, rien à installer. Le programme n'est pas signé : Windows peut afficher un avertissement au premier lancement. Les versions suivantes s'installent depuis le programme : Version, « Chercher une mise à jour ».

1. Sur le téléphone : Réglages, Ordinateur, « Activer la synchronisation ». Un code s'affiche.
2. Sur le PC : page Téléphone, taper ce code.
3. Les mesures se copient du téléphone vers le PC quand les deux applications sont ouvertes sur le même Wi-Fi. Un VPN actif sur le téléphone peut l'empêcher.

La copie est chiffrée et rien n'est donné sans le code. Sur le PC, les mesures sont dans la session Windows, non chiffrées.

## Fichiers

- `Sentinelle-Sante_V1.8.0.apk` : l'application
- `Sentinelle-Sante_PC_V2.2.0.exe` : le programme pour PC
- `AIDE_Pixel.md` et `AIDE_PC.md` : les modes d'emploi
- `version-pc.txt` : lu par le programme pour PC, signé
- `version.json` : lu par l'application pour savoir si une version plus récente existe
- `LICENCE_hass-omron.txt` : licence du projet libre [hass-omron](https://github.com/eigger/hass-omron), dont vient le protocole de lecture

## Versions

- **1.8.0** (01/01/2027) : aperçu des pages avant impression ou partage, données reçues du tensiomètre ; la réception reprend bien quand l'application est rouverte aussitôt fermée
- **1.7.0** et **PC 2.2.0** (31/12/2026) : aide dans les deux applications
- **1.6.1** (31/12/2026) : plus de cadre de couleur autour de la feuille imprimée
- **1.6.0** (31/12/2026) : son au départ de chaque mesure, nouvelle feuille PDF avec notes numérotées et courbe au choix, longues séries sur plusieurs pages
- **PC 2.1.0** (31/12/2026) : aperçu avant impression
- **PC 2.0.0** (31/12/2026) : vraie application Windows, sans Microsoft Edge ; courbe au choix dans le PDF, notes numérotées, bras indiqué à chaque mesure
- **PC 1.1.2** (31/12/2026) : numéro et notes de version, mise à jour depuis le programme
- **1.5.1** et **PC 1.1.1** (31/12/2026) : programme pour PC, synchronisation par le Wi-Fi, réglages accessibles dès l'ouverture
- **1.4.1** (31/12/2026) : première version publiée
