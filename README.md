# Rmuse

## Français

Une réinterprétation non officielle de l’expérience Muse Charm pour Rabbit R1, enrichie de fonctionnalités supplémentaires.

Les versions signées sont disponibles dans les Releases. Installation Android sur Rabbit R1 à réaliser par l’utilisateur. Projet indépendant de Meta et Rabbit ; mentions légales et licences incluses dans l’APK.

### Fonctionnalités

- **Expérience Muse :** conversations vocales et textuelles, conversation principale et fils séparés.
- **Appareil photo :** accès rapide par double-clic du bouton latéral, avec image et question vocale dans la conversation active.
- **Dictée et navigation :** durée de dictée configurable, commandes physiques du Rabbit, suivi automatique des nouveaux messages uniquement lorsque vous êtes en bas du fil.
- **Spaces :** accès aux Spaces retrouvés dans l’historique Muse accessible et actualisation manuelle.
- **Personnalisation :** interface claire ou sombre, avatar et couleurs, disposition des six raccourcis personnalisable, avec retour aux réglages par défaut.
- **Fonctions locales :** caméra, notes vocales, jeux, Wi-Fi, volume et luminosité ; exploration sans jeton possible.
- **Langues :** français, anglais, allemand, espagnol, italien, russe, coréen et japonais.
- **Connexion et protection :** saisie ou scan QR du jeton SDK, appairage Muse, verrouillage local et mode kiosque sur les appareils correctement provisionnés.
- **Mises à jour :** téléchargements OTA signés avec vérification quotidienne et installation à la demande.

## English

An unofficial reimagining of the Muse Charm experience for Rabbit R1, enhanced with additional features.

Signed releases are available in the Releases section. Users are responsible for installing the Android application on their Rabbit R1. An independent project, unaffiliated with Meta or Rabbit; legal notices and licenses are included in the APK.

### Features

- **Muse experience:** voice and text conversations, a main conversation and separate threads.
- **Camera:** quick access by double-clicking the side button, with a photo and voice question in the active conversation.
- **Dictation and navigation:** configurable dictation length, physical Rabbit controls, automatic follow of new messages only while at the bottom of the thread.
- **Spaces:** access to Spaces recovered from available Muse history and manual refresh.
- **Personalization:** light or dark interface, avatar and accent colors, customizable six-shortcut layout, and restore default layout.
- **Local features:** camera, voice notes, games, Wi-Fi, volume and brightness; explore without a token.
- **Languages:** French, English, German, Spanish, Italian, Russian, Korean and Japanese.
- **Connection and protection:** SDK token entry or QR scanning, Muse pairing, local lock and kiosk mode on correctly provisioned devices.
- **Updates:** signed OTA downloads with a daily check and on-demand installation.

---

## Installer CipherOS et Rmuse — Français

> **Attention :** seulement sur votre propre Rabbit R1. Déverrouiller le bootloader et flasher efface les données, réduit la protection au démarrage et peut rendre l'appareil inutilisable. Rabbit indique que le mode développeur annule sa garantie. Sauvegardez vos données et conservez une solution de restauration avant de commencer.

> **Assistance par un agent IA :** si vous utilisez ChatGPT, Claude ou Muse en mode agent sur un PC ou Mac, avec accès autorisé à l'ordinateur et au terminal, l'agent peut vous accompagner et effectuer les étapes compatibles à votre place. Gardez le contrôle des confirmations de déverrouillage, d'effacement et de flash ; ne partagez jamais votre mot de passe ni votre jeton SDK dans la conversation.

### Préparer le Rabbit R1

- Un ordinateur (Mac, Windows ou Linux), un câble USB-C **de données**, une batterie suffisamment chargée et au moins 7 Go libres.
- [Android SDK Platform-Tools (ADB/Fastboot)](https://developer.android.com/tools/releases/platform-tools) ; sous Windows, les pilotes USB indiqués par le [Rabbit R1 Flash Tool officiel](https://rabbit-hmi-oss.github.io/flashing/).
- Suivez [la procédure officielle de Rabbit](https://www.rabbit.tech/support/article/unlock-bootloader-rabbit-r1) pour activer le mode développeur et autoriser le déverrouillage, puis utilisez le Flash Tool pour entrer en fastboot. Il faut un bootloader effectivement déverrouillé. Ne sélectionnez pas « Flash Stock ROM » pour installer CipherOS.

### Installer la ROM uniquement (voie recommandée pour Rmuse)

1. Téléchargez l'image **CipherOS 6.0 (Android 15, bêta officielle de mars 2025)** conçue pour le Rabbit R1, depuis [le dépôt du mainteneur CipherOS sur SourceForge](https://sourceforge.net/projects/cipheros/files/CipherOS-6/r1/CipherOS-6.0-ALTAIR-cipher_r1-20250316-1965-BETA-OFFICIAL-GAPPS-images.zip/download). C'est le fichier de référence utilisé pour cette installation (2 119 331 360 octets). SHA-256 de référence : `4a3adbb5202b43a6e64b26dfc6ff28761e8f185170b427eca25385a289b619ac` ; relevé de téléchargement vérifié, pas une signature de l'éditeur.
2. Dans un terminal avec Fastboot disponible, vérifiez l'appareil avec `fastboot devices`, `fastboot getvar product` (attendu : `k65v1_64_bsp`) et `fastboot getvar unlocked` (attendu : `yes`). Arrêtez si ces vérifications échouent.
3. D'après [le guide officiel CipherOS](https://cipheros.org.in/blog/cipheros-on-rabbitr1), flashez cette archive d'images sans la modifier, puis redémarrez. **L'option `-w` efface les données :** 

   ```sh
   fastboot update "CipherOS-6.0-ALTAIR-cipher_r1-20250316-1965-BETA-OFFICIAL-GAPPS-images.zip" -w
   fastboot reboot
   ```

   Ne débranchez pas le câble pendant les écritures. En cas d'erreur, arrêtez et consultez [la documentation de flash](https://wiki.cipheros.org.in/flashing/) et [le guide spécifique R1 du projet r1-muse](https://github.com/datasurfer82/r1-muse/blob/main/docs/install-cipheros.md). Ne flashez pas d'images arbitraires. La compatibilité de CipherOS 7 / Android 16 avec toutes les fonctions Rmuse n'est pas établie.
4. Une fois Android démarré, téléchargez uniquement l'APK signé Rmuse depuis [la dernière release](https://github.com/Eb0m/Rmuse-OS/releases/latest), puis installez-le sur votre appareil avec ADB autorisé (ex. `adb install "Rmuse-x.y.z-release.apk"`, en remplaçant le nom du fichier). Suivez l'appairage Rmuse avec votre propre jeton SDK. Le mappage du bouton latéral et le kiosque complet nécessitent une configuration/provisionnement Android compatible : installer l'APK seul ne confère pas les droits Device Owner. Si une ancienne application de signature différente bloque l'installation, arrêtez : sa désinstallation effacerait ses données locales. Après la configuration, désactivez le débogage USB lorsqu'il n'est pas nécessaire.

### À propos de l'installateur communautaire

L'[installateur Chrome du projet datasurfer82/r1-muse](https://r1-muse.pages.dev/) est un outil tiers distinct de Rmuse. [Son dépôt GitHub](https://github.com/datasurfer82/r1-muse) indique qu'il installe également **son APK Muse communautaire**, le Wi-Fi et le jeton SDK. Il n'installe donc pas Rmuse. Ne saisissez pas de jeton dans cet outil si vous souhaitez installer Rmuse ; son parcours documenté ne garantit pas une option ROM seule. La ROM CipherOS ci-dessus est distribuée par [le projet CipherOS](https://github.com/CipherOS), pas par Rmuse.

Pour revenir à rabbitOS : suivez les indications du [Rabbit R1 Flash Tool officiel](https://rabbit-hmi-oss.github.io/flashing/) avec les [firmwares d'origine](https://github.com/rabbit-hmi-oss/firmware/releases). La restauration peut effacer les données ; ne reverrouillez jamais un bootloader sur une ROM modifiée.

## Installing CipherOS and Rmuse — English

> **Warning:** only modify a Rabbit R1 you own. Unlocking and flashing erase data, weaken boot-time protection and may render the device unusable. Rabbit says developer mode voids its warranty. Back up your data and prepare a recovery option beforehand.

> **AI agent assistance:** if you use ChatGPT, Claude or Muse in agent mode on a PC or Mac, with authorized computer and terminal access, the agent can guide you and carry out supported steps on your behalf. Keep control of unlock, wipe and flash confirmations; never share your password or SDK token in the chat.

### Prepare your Rabbit R1

- A computer (Mac, Windows or Linux), a USB-C **data** cable, adequate battery charge and at least 7 GB of free storage.
- [Android SDK Platform-Tools (ADB/Fastboot)](https://developer.android.com/tools/releases/platform-tools); Windows users need the USB drivers linked by the [official Rabbit R1 Flash Tool](https://rabbit-hmi-oss.github.io/flashing/).
- Follow [Rabbit's official unlock guide](https://www.rabbit.tech/support/article/unlock-bootloader-rabbit-r1) to enable developer mode and authorize unlocking, then enter fastboot with the Flash Tool. The bootloader must actually be unlocked. Do not select “Flash Stock ROM” to install CipherOS.

### Install only the ROM (recommended route for Rmuse)

1. Download the Rabbit R1-specific **CipherOS 6.0 (Android 15, official March 2025 beta)** from [the CipherOS maintainer's SourceForge release](https://sourceforge.net/projects/cipheros/files/CipherOS-6/r1/CipherOS-6.0-ALTAIR-cipher_r1-20250316-1965-BETA-OFFICIAL-GAPPS-images.zip/download). This is the reference file used for this installation (2,119,331,360 bytes). Reference SHA-256: `4a3adbb5202b43a6e64b26dfc6ff28761e8f185170b427eca25385a289b619ac`; a verified download hash, not a publisher signature.
2. In a terminal with Fastboot available, check the device using `fastboot devices`, `fastboot getvar product` (expected: `k65v1_64_bsp`) and `fastboot getvar unlocked` (expected: `yes`). Stop if these checks fail.
3. Following the [official CipherOS guide](https://cipheros.org.in/blog/cipheros-on-rabbitr1), flash the unmodified images archive and reboot. **The `-w` flag wipes user data:**

   ```sh
   fastboot update "CipherOS-6.0-ALTAIR-cipher_r1-20250316-1965-BETA-OFFICIAL-GAPPS-images.zip" -w
   fastboot reboot
   ```

   Keep the cable connected while writing. Stop on any error and consult the [flashing documentation](https://wiki.cipheros.org.in/flashing/) and the [R1-specific r1-muse guide](https://github.com/datasurfer82/r1-muse/blob/main/docs/install-cipheros.md). Do not flash arbitrary images. Compatibility of CipherOS 7 / Android 16 with all Rmuse features is unverified.
4. Once Android starts, download only the signed Rmuse APK from the [latest release](https://github.com/Eb0m/Rmuse-OS/releases/latest) and install it on your device using authorized ADB (e.g. `adb install "Rmuse-x.y.z-release.apk"`, replacing the filename). Complete Rmuse pairing with your own SDK token. Side-button mapping and the full kiosk require compatible Android configuration/provisioning: installing the APK alone does not grant Device Owner privileges. If an older app with a different signature blocks the installation, stop: uninstalling it would erase its local data. Disable USB debugging after setup when it is not needed.

### About the community installer

The [datasurfer82/r1-muse Chrome installer](https://r1-muse.pages.dev/) is a third-party tool separate from Rmuse. [Its GitHub repository](https://github.com/datasurfer82/r1-muse) explains that it also installs **its own community Muse APK**, joins Wi-Fi and provisions the SDK token. It does not install Rmuse. If your goal is Rmuse, do not enter a token in that installer; its documented flow does not guarantee a ROM-only option. The CipherOS ROM above is distributed by [the CipherOS project](https://github.com/CipherOS), not Rmuse.

To return to rabbitOS, follow the [official Rabbit R1 Flash Tool](https://rabbit-hmi-oss.github.io/flashing/) instructions with [stock firmware](https://github.com/rabbit-hmi-oss/firmware/releases). Restoration may erase data; never relock the bootloader over a modified ROM.
