# Welt Teilen 4 (Mod für FTB Evolution 2)

Eure gemeinsame Welt liegt in einem **privaten** GitHub-Repository. Wer eingeladen ist, holt sie sich mit dem Mod,
spielt, und danach lädt der Mod den neuen Stand wieder hoch. Ihr spielt **abwechselnd**, nicht gleichzeitig.
Es können mehrere Freunde mitmachen, alle Eingeladenen dürfen hochladen.

Website mit Download und Anleitung: <https://raketenbomber.github.io/welt-teilen/>

## Alle
1. `weltteilen-4.0.0.jar` in den `mods`-Ordner legen, ältere `weltteilen`-Dateien löschen.
2. Einzelspieler → unten **GitHub**. Der Mod führt durch [Konto](https://github.com/signup) und
   [Token](https://github.com/settings/tokens/new?scopes=repo&description=Welt%20Teilen%20Mod) (Haken bei `repo` ist gesetzt).
   Token kopieren, **Einfügen**. Mit der GitHub CLI (`gh auth login`) ist kein Token nötig.

## Welt teilen
**Anlegen** (privates Repository) → **Hochladen** (vorher eine Kopie machen) → **Einladen** (GitHub-Name des Freundes).

## Mitspielen
GitHub-Namen verschicken → **Neu laden** → **Annehmen** → **Spielen**.

## Gut zu wissen
- Jeder hat sein eigenes Inventar und seine eigene Position.
- Nach dem ersten Upload werden nur geänderte Dateien übertragen. Die letzten 3 Stände bleiben auf GitHub.
- Vor dem Ersetzen wird die alte Welt nach `weltteilen/backups` verschoben.
- **Entsperren** nur benutzen, wenn der andere wirklich nicht mehr spielt, z. B. nach einem Absturz.
- In öffentliche Repositorys lädt der Mod nichts hoch, weil die Welt unverschlüsselt ist.
- Das Token liegt unverschlüsselt in `C:\Users\<du>\.weltteilen\config.json`. Gib es niemandem.

