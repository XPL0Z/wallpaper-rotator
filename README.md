# wallpaper-rotator

Un prompt pour Claude Code ou OpenCode. Il leur fait générer un petit outil
pour Linux, macOS et Windows qui, toutes les 2 heures, met une image en fond
d'écran avec une chance sur 10.

## Utilisation

Clone le dépôt, ouvre Claude Code ou OpenCode dans le dossier, puis tape :

```
/wallpaper
```

Sans ces outils, copie le contenu de [`PROMPT.md`][prompt] dans ton assistant.

## Fichiers

- `PROMPT.md` : le prompt, la référence.
- `.claude/commands/wallpaper.md` : la commande `/wallpaper` de Claude Code.
- `.opencode/command/wallpaper.md` : la commande `/wallpaper` d'OpenCode.

Les deux commandes reprennent le texte de `PROMPT.md` sous un en-tête
`description`. Après un changement du prompt, régénère-les :

```sh
for f in .claude/commands/wallpaper.md .opencode/command/wallpaper.md; do
  { sed -n '1,4p' "$f"; cat PROMPT.md; } > "$f.tmp" && mv "$f.tmp" "$f"
done
```

## Réglages

L'URL de l'image (`IMAGE_URL`) et la probabilité (`CHANCE`) sont dans le
prompt, et ensuite en haut des scripts générés.

## Avertissement

N'installe l'outil que sur des machines où tu en as le droit. Une image
« Pwned / Hacker » sur un poste qui n'est pas le tien peut déclencher une vraie
alerte de sécurité. Les scripts générés restent visibles (`wallpaper-rotator`)
et se retirent avec `uninstall`, qui remet le fond d'écran d'origine.

[prompt]: PROMPT.md
