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

> **Attention :** déverrouiller le bootloader et flasher efface les données, réduit la protection au démarrage et peut rendre le R1 inutilisable. Sauvegardez vos données. Intervenez uniquement sur votre propre appareil.

### 1. Prérequis

- Rabbit R1 chargé, ordinateur Windows/macOS/Linux, câble USB-C **de données**, au moins 7 Go libres.
- [Android SDK Platform-Tools (ADB/Fastboot)](https://developer.android.com/tools/releases/platform-tools). Sur Windows, installez les pilotes indiqués dans le [Rabbit R1 Flash Tool](https://rabbit-hmi-oss.github.io/flashing/).
- Suivez le [guide officiel Rabbit](https://www.rabbit.tech/support/article/unlock-bootloader-rabbit-r1) pour activer le mode développeur, déverrouiller le bootloader et accéder à fastboot.

### 2. Installer CipherOS

Téléchargez [CipherOS 6.0 pour Rabbit R1 (Android 15, bêta de mars 2025)](https://sourceforge.net/projects/cipheros/files/CipherOS-6/r1/CipherOS-6.0-ALTAIR-cipher_r1-20250316-1965-BETA-OFFICIAL-GAPPS-images.zip/download). C'est la ROM de référence testée avec Rmuse (2 119 331 360 octets).

SHA-256 de référence : `4a3adbb5202b43a6e64b26dfc6ff28761e8f185170b427eca25385a289b619ac` (empreinte du fichier, pas une signature de l’éditeur).

Dans le terminal, vérifiez l'appareil :

```sh
fastboot devices
fastboot getvar product
fastboot getvar unlocked
```

Le produit doit être `k65v1_64_bsp` et le bootloader déverrouillé (`yes`). Si ce n'est pas le cas, arrêtez. Suivez le [guide officiel CipherOS](https://cipheros.org.in/blog/cipheros-on-rabbitr1), puis lancez depuis le dossier contenant l'image :

```sh
fastboot update "CipherOS-6.0-ALTAIR-cipher_r1-20250316-1965-BETA-OFFICIAL-GAPPS-images.zip" -w
fastboot reboot
```

**L'option `-w` efface les données.** Ne débranchez pas le câble pendant les écritures. En cas d'erreur, arrêtez et consultez [la documentation de flash](https://wiki.cipheros.org.in/flashing/). Android 16 n'est pas encore validé avec Rmuse.

### 3. Installer Rmuse

Une fois Android démarré, activez et autorisez le débogage USB, puis téléchargez uniquement l'APK signé depuis [Releases](https://github.com/Eb0m/Rmuse-OS/releases/latest).

```sh
adb devices
adb install "Rmuse-x.y.z-release.apk"
```

Remplacez le nom par celui du fichier téléchargé. Si la signature d'une ancienne application empêche l'installation, arrêtez : sa désinstallation effacerait ses données locales.

### 4. Configurer l'application

Ouvrez Rmuse, choisissez la langue, scannez ou saisissez votre **propre jeton SDK**, puis effectuez l'appairage avec Muse. Le kiosque permanent et le bouton latéral nécessitent un appareil Android correctement provisionné et l'autorisation d'accessibilité. L'APK seul ne confère pas les droits de [propriétaire de l'appareil](https://developer.android.com/work/dpc/dedicated-devices). Désactivez le débogage USB lorsqu'il n'est plus nécessaire.

**Installateur Web alternatif :** [datasurfer82/r1-muse](https://github.com/datasurfer82/r1-muse) propose [un installateur Chrome](https://r1-muse.pages.dev/) qui installe aussi son propre Muse. Pour Rmuse, privilégiez la ROM seule et ne saisissez pas de jeton dans cet outil tiers. La ROM est distribuée par CipherOS, pas par Rmuse.

**Assistance IA :** ChatGPT, Claude ou Muse en mode agent, avec accès autorisé à votre ordinateur et au terminal, peuvent vous accompagner. Validez vous-même les opérations de déverrouillage, d'effacement et de flash. Ne partagez jamais vos identifiants ni votre jeton.

**Restauration :** utilisez le [Flash Tool officiel Rabbit](https://rabbit-hmi-oss.github.io/flashing/) et les [firmwares d'origine](https://github.com/rabbit-hmi-oss/firmware/releases). Ne reverrouillez jamais le bootloader sur une ROM modifiée.

## Installing CipherOS and Rmuse — English

> **Warning:** unlocking the bootloader and flashing erases data, weakens boot-time protection and may render the R1 unusable. Back up your data and only modify a device you own.

### 1. Requirements

- A charged Rabbit R1, a Windows/macOS/Linux computer, a USB-C **data** cable, at least 7 GB of free storage.
- [Android SDK Platform-Tools (ADB/Fastboot)](https://developer.android.com/tools/releases/platform-tools). On Windows, install the drivers linked from the [Rabbit R1 Flash Tool](https://rabbit-hmi-oss.github.io/flashing/).
- Follow the [official Rabbit unlock guide](https://www.rabbit.tech/support/article/unlock-bootloader-rabbit-r1) to enable developer mode, unlock the bootloader and enter fastboot.

### 2. Install CipherOS

Download [CipherOS 6.0 for Rabbit R1 (Android 15, March 2025 beta)](https://sourceforge.net/projects/cipheros/files/CipherOS-6/r1/CipherOS-6.0-ALTAIR-cipher_r1-20250316-1965-BETA-OFFICIAL-GAPPS-images.zip/download). This is the reference ROM tested with Rmuse (2,119,331,360 bytes).

Reference SHA-256: `4a3adbb5202b43a6e64b26dfc6ff28761e8f185170b427eca25385a289b619ac` (file hash, not a publisher signature).

In your terminal, check the device:

```sh
fastboot devices
fastboot getvar product
fastboot getvar unlocked
```

The product must be `k65v1_64_bsp` and the bootloader unlocked (`yes`). Stop if these checks fail. Follow the [official CipherOS guide](https://cipheros.org.in/blog/cipheros-on-rabbitr1), then run from the folder containing the image:

```sh
fastboot update "CipherOS-6.0-ALTAIR-cipher_r1-20250316-1965-BETA-OFFICIAL-GAPPS-images.zip" -w
fastboot reboot
```

**The `-w` option erases data.** Keep the cable connected while writing. Stop on errors and consult the [flashing documentation](https://wiki.cipheros.org.in/flashing/). Android 16 compatibility has not been validated with Rmuse.

### 3. Install Rmuse

Once Android starts, enable and authorize USB debugging, then download only the signed APK from [Releases](https://github.com/Eb0m/Rmuse-OS/releases/latest).

```sh
adb devices
adb install "Rmuse-x.y.z-release.apk"
```

Replace the filename with your download. If a differently signed older app blocks installation, stop: uninstalling it erases its local data.

### 4. Set up the app

Open Rmuse, choose your language, scan or enter **your own SDK token**, and complete Muse pairing. Permanent kiosk and the side button require a correctly provisioned Android device and accessibility permission. The APK alone does not grant [Device Owner](https://developer.android.com/work/dpc/dedicated-devices) privileges. Disable USB debugging when no longer needed.

**Alternative Web installer:** [datasurfer82/r1-muse](https://github.com/datasurfer82/r1-muse) offers a [Chrome installer](https://r1-muse.pages.dev/) that also installs its own Muse app. For Rmuse, prefer the ROM-only route and do not enter your token in the third-party tool. CipherOS, not Rmuse, distributes the ROM.

**AI assistance:** ChatGPT, Claude or Muse in agent mode with authorized computer and terminal access can assist. Confirm unlock, wipe and flash operations yourself. Never share credentials or your token.

**Recovery:** use the [official Rabbit Flash Tool](https://rabbit-hmi-oss.github.io/flashing/) and [stock firmware](https://github.com/rabbit-hmi-oss/firmware/releases). Never relock the bootloader over a modified ROM.
