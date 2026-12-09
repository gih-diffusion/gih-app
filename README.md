# GIH – application Android

Application du système **GIH** : affichage des drones et aéronefs proches de
l'hélicoptère (radar, carte, vue 3D) à partir du boîtier récepteur GIH, relié en
Bluetooth.

Ce dépôt sert uniquement à **diffuser l'application** (fichier APK) et ses mises à jour.

## Installer

Scanner ce QR code avec l'appareil photo du téléphone Android :

![QR code d'installation](qr_installation.png)

ou ouvrir ce lien sur le téléphone :
**https://github.com/gih-diffusion/gih-app/releases/latest/download/GIH.apk**

1. Le fichier `GIH.apk` se télécharge.
2. Ouvrir le fichier téléchargé. La première fois, Android demande d'autoriser
   l'installation depuis le navigateur : accepter.
3. Installer, puis ouvrir **GIH** et accepter les accès Bluetooth et position
   (indispensables pour joindre le boîtier et aider son GPS).

Le lien et le QR code donnent toujours la **dernière version**.

## Mises à jour

L'application vérifie elle-même, au démarrage puis toutes les 6 heures, si une
nouvelle version est publiée ici. Elle propose alors de l'installer : le fichier
se télécharge et Android installe la mise à jour par-dessus l'ancienne version
(réglages et cartes conservés).

Historique des versions : [Releases](https://github.com/gih-diffusion/gih-app/releases).

## Bon à savoir

- Jusqu'à **3 téléphones** peuvent être connectés au même boîtier ; les réglages
  (volume d'alerte, LED, noms des drones) sont gardés par le boîtier et partagés.
- GIH est une **aide à la vigilance** (prototype, non certifié) : il ne remplace ni
  la veille visuelle ni un système anticollision certifié.
