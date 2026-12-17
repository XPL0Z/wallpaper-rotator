---
description: Génère un outil qui change le fond d'écran (1/10, toutes les 2 h)
---

## Objectif

Crée un petit outil multiplateforme (Linux, macOS, Windows) qui change le fond
d'écran de l'utilisateur courant. Une tâche planifiée le lance toutes les
2 heures. À chaque exécution, il n'y a qu'une chance sur 10 que le fond d'écran
change. Les 9 autres fois, le script s'arrête sans rien faire.

## Règle du 1/10

- À chaque exécution, tire un nombre entier aléatoire entre 0 et 9.
- Ne change le fond d'écran que si ce nombre vaut 0. Sinon, quitte avec le
  code 0.
- Mets la probabilité dans une variable en haut de chaque script (`CHANCE=10`,
  pour une chance sur 10), pour la changer facilement.
- Une option `--force` saute le tirage, pour tester.
- Une option `--dry-run` affiche ce qui serait fait sans rien changer.
- Une option `--restore` remet le fond d'écran d'origine.

## Image

- L'image vient de cette URL :
  `https://geek911.com/wp-content/uploads/2021/04/bigstock-Pwned-Computer-Usurp-Hacker-An-358683683-1024x683.jpg`
- Mets l'URL dans une variable en haut de chaque script (`IMAGE_URL`), pour la
  changer facilement.
- Télécharge-la une seule fois dans un cache local :
  `~/.cache/wallpaper-rotator/wallpaper.jpg` sous Linux et macOS,
  `%LOCALAPPDATA%\wallpaper-rotator\wallpaper.jpg` sous Windows. Utilise `curl`
  ou `wget` sous Linux et macOS, et `Invoke-WebRequest` sous Windows.
- Ne la télécharge à nouveau que si le cache manque ou est vide. Si le
  téléchargement échoue et qu'il n'y a pas de cache, écris l'erreur dans le
  journal et quitte sans erreur.
- Vérifie que le fichier téléchargé est bien une image (type MIME ou taille non
  nulle) avant de l'appliquer.
- Avant le premier changement, sauvegarde le fond d'écran d'origine (son chemin
  ou une copie du fichier) dans le dossier de cache. `--restore` le remet.

## Changement du fond d'écran, selon l'OS

- **Linux** : détecte l'environnement de bureau (`XDG_CURRENT_DESKTOP`).
  - GNOME, Ubuntu, Cinnamon : `gsettings set org.gnome.desktop.background
    picture-uri` et `picture-uri-dark`.
  - KDE Plasma : `plasma-apply-wallpaperimage`.
  - XFCE : `xfconf-query` sur toutes les propriétés `last-image`.
  - Sinon : `feh --bg-fill` si la commande existe, ou un message d'erreur
    clair.
  - Attention : cron n'a pas la session graphique. Le script doit retrouver
    `DBUS_SESSION_BUS_ADDRESS` (`unix:path=/run/user/$(id -u)/bus`) et
    `DISPLAY` pour que `gsettings` fonctionne depuis cron.
- **macOS** : `osascript -e 'tell application "System Events" to tell every
  desktop to set picture to "<chemin>"'`.
- **Windows** : PowerShell, avec `SystemParametersInfo` (`SPI_SETDESKWALLPAPER`,
  `SPIF_UPDATEINIFILE | SPIF_SENDCHANGE`) via `Add-Type`.

## Planification toutes les 2 heures

- **Linux** : une ligne crontab pour l'utilisateur courant, `0 */2 * * *`,
  ajoutée sans écraser les entrées existantes et marquée d'un commentaire
  `# wallpaper-rotator` pour la retrouver.
- **macOS** : un LaunchAgent dans `~/Library/LaunchAgents/` avec
  `StartInterval` à 7200 (cron marche mal avec les permissions de macOS). Si
  tu gardes cron, explique pourquoi.
- **Windows** : une tâche planifiée de l'utilisateur courant (`schtasks /create
  /sc hourly /mo 2` ou `Register-ScheduledTask`), qui lance PowerShell sans
  fenêtre visible.

## Fichiers à produire

- `wallpaper.sh` : le script Linux et macOS (bash, pas de dépendance au-delà
  des outils du système).
- `wallpaper.ps1` : le script Windows.
- `install.sh` et `install.ps1` : ils installent la tâche planifiée et sont
  idempotents (relancés, ils ne créent pas de doublon).
- `uninstall.sh` et `uninstall.ps1` : ils lancent `--restore`, retirent la
  tâche planifiée et suppriment le cache.
- `README.md` : installation, test (`--force`, `--dry-run`), restauration
  (`--restore`), changement de l'URL de l'image et de la probabilité,
  désinstallation.

## Contraintes

- Aucun droit administrateur : tout se fait pour l'utilisateur courant.
- Un journal court dans `~/.local/state/wallpaper-rotator.log` (ou
  `%LOCALAPPDATA%\wallpaper-rotator\wallpaper-rotator.log` sous Windows) :
  date, tirage, téléchargement, erreurs.
- La tâche ne doit pas être cachée : elle porte un nom explicite
  (`wallpaper-rotator`) et se retire avec le script de désinstallation.
- Teste sur l'OS de la machine courante avec `--dry-run`, puis `--force`, puis
  `--restore`, et dis-moi ce que tu n'as pas pu tester sur les autres OS.
