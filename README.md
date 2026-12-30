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

> **Attention :** le déverrouillage et le flash peuvent effacer les données du Rabbit R1 et rendre l’appareil inutilisable. Sauvegardez vos données et n'intervenez que sur votre propre appareil.

**Prérequis :** un Rabbit R1 chargé, un PC/Mac/Linux, un câble USB-C de données, Chrome et les [outils ADB/Fastboot](https://developer.android.com/tools/releases/platform-tools).

1. **Préparer le R1.** Suivez le [guide de déverrouillage officiel Rabbit](https://www.rabbit.tech/support/article/unlock-bootloader-rabbit-r1) et utilisez le [Rabbit R1 Flash Tool](https://rabbit-hmi-oss.github.io/flashing/) pour accéder au mode fastboot.
2. **Installer CipherOS.** Téléchargez [CipherOS 6.0 pour Rabbit R1 (Android 15)](https://sourceforge.net/projects/cipheros/files/CipherOS-6/r1/CipherOS-6.0-ALTAIR-cipher_r1-20250316-1965-BETA-OFFICIAL-GAPPS-images.zip/download) et suivez le [guide d’installation CipherOS](https://cipheros.org.in/blog/cipheros-on-rabbitr1). Vérifiez le modèle, le déverrouillage et l'intégrité de la ROM avant de flasher. Ne débranchez pas le câble pendant l’installation. La compatibilité Android 16 n'est pas encore confirmée.
3. **Installer Rmuse.** Une fois Android démarré, téléchargez l’APK signé depuis [Releases](https://github.com/Eb0m/Rmuse-OS/releases/latest) et installez-le avec ADB autorisé : `adb install "Rmuse-x.y.z-release.apk"` (remplacez le nom par celui du fichier téléchargé).
4. **Configurer Rmuse.** Ouvrez l’application, choisissez votre langue, ajoutez votre jeton SDK (QR code ou saisie), puis effectuez l’appairage. Le kiosque complet nécessite le provisionnement Android compatible et l'autorisation du bouton latéral.

**Alternative :** l’[installateur Web de datasurfer82](https://r1-muse.pages.dev/) ([GitHub et documentation](https://github.com/datasurfer82/r1-muse)) installe aussi son propre Muse. Pour Rmuse, ne lui communiquez pas votre jeton ; privilégiez la ROM seule. Si une ancienne application de signature différente empêche l’installation, sa désinstallation efface ses données locales.

**Besoin d’aide ?** Un agent ChatGPT, Claude ou Muse sur ordinateur, avec accès autorisé au terminal, peut vous accompagner. Validez vous-même les opérations de déverrouillage et d’effacement. Ne partagez pas votre mot de passe ni votre jeton.

Pour restaurer rabbitOS, utilisez le [Flash Tool officiel](https://rabbit-hmi-oss.github.io/flashing/) et les [firmwares d’origine](https://github.com/rabbit-hmi-oss/firmware/releases). Ne reverrouillez jamais le bootloader sur une ROM modifiée.

## Installing CipherOS and Rmuse — English

> **Warning:** unlocking and flashing may erase the Rabbit R1's data and render it unusable. Back up your data and only modify a device you own.

**Requirements:** a charged Rabbit R1, a PC/Mac/Linux computer, a USB-C data cable, Chrome and [ADB/Fastboot tools](https://developer.android.com/tools/releases/platform-tools).

1. **Prepare the R1.** Follow the [official Rabbit unlock guide](https://www.rabbit.tech/support/article/unlock-bootloader-rabbit-r1) and use the [Rabbit R1 Flash Tool](https://rabbit-hmi-oss.github.io/flashing/) to enter fastboot.
2. **Install CipherOS.** Download [CipherOS 6.0 for Rabbit R1 (Android 15)](https://sourceforge.net/projects/cipheros/files/CipherOS-6/r1/CipherOS-6.0-ALTAIR-cipher_r1-20250316-1965-BETA-OFFICIAL-GAPPS-images.zip/download) and follow the [CipherOS installation guide](https://cipheros.org.in/blog/cipheros-on-rabbitr1). Verify the device model, unlock status and ROM integrity before flashing. Keep the cable connected during installation. Android 16 compatibility is not yet confirmed.
3. **Install Rmuse.** Once Android starts, download the signed APK from [Releases](https://github.com/Eb0m/Rmuse-OS/releases/latest) and install it using authorized ADB: `adb install "Rmuse-x.y.z-release.apk"` (replace the filename with your download).
4. **Set up Rmuse.** Open the app, choose your language, add your SDK token (QR code or manual entry), and pair. Full kiosk mode requires compatible Android provisioning and side-button permission.

**Alternative:** the [datasurfer82 Web installer](https://r1-muse.pages.dev/) ([GitHub and documentation](https://github.com/datasurfer82/r1-muse)) also installs its own Muse app. For Rmuse, do not provide your token there; prefer installing the ROM alone. If an older app with a different signature blocks installation, uninstalling it erases its local data.

**Need help?** An AI agent such as ChatGPT, Claude or Muse with authorized computer and terminal access can assist. Confirm unlock and wipe operations yourself. Never share your password or token.

To restore rabbitOS, use the [official Flash Tool](https://rabbit-hmi-oss.github.io/flashing/) and [stock firmware](https://github.com/rabbit-hmi-oss/firmware/releases). Never relock the bootloader over a modified ROM.
