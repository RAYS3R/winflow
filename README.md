<p align="center">
  <img src="docs/icone.png" width="112" alt="">
</p>

<h1 align="center">Winflow</h1>

<p align="center">
  <b>Une barre des tâches, un gestionnaire de fichiers et des widgets en verre liquide pour Windows 11.</b><br>
  <i>A liquid-glass taskbar, file manager and widgets for Windows 11.</i>
</p>

<p align="center">
  <a href="https://github.com/RAYS3R/winflow/releases/latest"><b>⬇ Télécharger la dernière version</b></a>
  &nbsp;·&nbsp; <a href="#installation">Installation</a>
  &nbsp;·&nbsp; <a href="#questions-fréquentes">FAQ</a>
  &nbsp;·&nbsp; <a href="https://github.com/RAYS3R/winflow/issues/new/choose">Signaler un bug</a>
</p>

<!--
  Captures d'écran : mets tes images dans docs/captures/ avec ces noms, elles s'afficheront ici.
  (Une vidéo ou un GIF de la goutte qui sort de la barre fait un excellent effet en tête.)
-->
<p align="center">
  <img src="docs/captures/apercu.png" width="900" alt="Winflow sur le bureau">
</p>

---

## Ce que fait Winflow

Winflow remplace la barre des tâches de Windows par une barre en **verre liquide** : le verre
déforme et floute en direct ce qu'il y a derrière, avec un reflet qui suit la souris. Tout ce qui
s'ouvre depuis la barre **sort de la barre comme une goutte**, se détache et prend sa forme.

### La barre des tâches
- Flottante, aux bords arrondis, ou collée en bas — icônes au centre ou à gauche.
- Applis épinglées et ouvertes, **aperçus en direct** des fenêtres au survol, grossissement léger
  des icônes, menus du clic droit avec les **listes de saut** (fichiers récents des applis).
- Zone de notification (Discord, Steam…), son, réseau, batterie, heure.
- Une barre par écran, et elle **se cache en plein écran** (vidéos, jeux).

### Les panneaux
- **Applis** : toutes les applis, fichiers récents, recherche (applis, fichiers, réglages de
  Windows, calculatrice).
- **Multitools** : Wi-Fi, Bluetooth, son, luminosité, musique en cours, calendrier, verrouiller,
  veille, redémarrer, éteindre.
- **Mélangeur de son** : le volume de chaque appli.

### Les widgets
À gauche de la barre, au choix : **Musique** (Spotify, YouTube…), **Discord vocal** (couper le
micro, s'assourdir, raccrocher), **Performances** (processeur, mémoire, carte graphique),
**Météo**. Clic droit sur la barre → *Ajouter un widget*.

### Fichiers
Un gestionnaire de fichiers en verre : onglets (qu'on détache et raccroche comme dans un
navigateur), glisser-déposer avec l'Explorateur et les autres applis, archives ZIP, chemin
cliquable, menus de Windows 11.

### Paramètres
Le verre (flou, clarté, opacité, effet loupe, arc-en-ciel, arrondi), les animations, la barre,
Fichiers, le partage d'écran (visible ou non sur Discord/OBS), démarrer avec Windows.

<p align="center">
  <img src="docs/captures/panneau-applis.png" width="440" alt="Le panneau des applis">
  <img src="docs/captures/multitools.png" width="440" alt="Le multitools">
</p>
<p align="center">
  <img src="docs/captures/fichiers.png" width="900" alt="Fichiers">
</p>

---

## Installation

1. Télécharge **`Winflow-Setup-x.y.z.exe`** dans la [dernière version](https://github.com/RAYS3R/winflow/releases/latest).
2. Lance-le. Pas besoin d'être administrateur : Winflow s'installe pour ton compte seulement.
3. Windows peut afficher **« Windows a protégé votre ordinateur »** (SmartScreen) : c'est normal
   pour un nouveau programme qui n'est pas encore connu de Microsoft. Clique sur
   **Informations complémentaires**, puis **Exécuter quand même**.

Une version **portable** (zip, sans installation) est aussi proposée dans chaque version.

**Configuration requise** : Windows 11 (64 bits), une carte graphique compatible DirectX 11
(toutes les cartes récentes, y compris les puces intégrées).

### Mettre à jour
Télécharge la nouvelle version et installe-la par-dessus : Winflow est arrêté proprement, tes
réglages sont gardés.

### Désinstaller
*Paramètres de Windows → Applications → Winflow → Désinstaller*. La barre et les icônes du
bureau de Windows reviennent ; on te demande si tu veux garder tes réglages.

---

## Questions fréquentes

**La barre de Windows n'est pas revenue après l'arrêt de Winflow.**
Menu Démarrer → *Winflow* → **Rendre la barre de Windows**. (Ou, dans un terminal :
`winflow.exe --restaurer`.) Normalement, elle revient toute seule, même si Winflow plante.

**La barre ne se cache pas en plein écran.**
Vérifie *Paramètres de Winflow → Barre des tâches → Masquer en plein écran*. Si ça persiste,
ouvre un ticket en joignant le fichier `%APPDATA%\Winflow\journal-plein-ecran.txt`.

**Mes amis ne voient pas la barre quand je partage mon écran sur Discord.**
C'est voulu par défaut (le verre lit l'écran, il est donc caché de la capture). Pour qu'elle soit
visible : *multitools → Visible en partage d'écran*, ou *Paramètres → Partage d'écran*.

**Le widget Discord demande un « Client ID ».**
Discord n'autorise le contrôle du micro qu'à une application enregistrée. La mise en place se
fait une seule fois et est expliquée pas à pas dans le panneau du widget.

**Mon antivirus se méfie de Winflow.**
Winflow surveille la touche Windows (pour ouvrir son panneau) et remplace la barre des tâches :
certains antivirus le signalent par prudence. Télécharge Winflow uniquement depuis cette page.

**Où sont mes réglages ?**
Dans `%APPDATA%\Winflow`.

**Le code source est-il disponible ?**
Non : Winflow est gratuit, mais son code n'est pas public.

---

## English

Winflow replaces the Windows 11 taskbar with a **liquid-glass** one: live blur and refraction of
what's behind it, panels that **drip out of the taskbar like a drop**, window previews, jump lists,
a system tray, widgets (music, Discord voice, performance, weather), a glass file manager with
tabs, and a settings app. The interface is currently in French.

Download the installer from the [latest release](https://github.com/RAYS3R/winflow/releases/latest).
If SmartScreen warns you, click *More info → Run anyway*. If the Windows taskbar ever doesn't come
back, use *Start → Winflow → Rendre la barre de Windows* (or run `winflow.exe --restaurer`).

---

## Licence

Winflow est **gratuit** (freeware) ; son code source n'est pas public. Voir [LICENCE.txt](LICENCE.txt).
© 2026 RAYS3R — tous droits réservés.
