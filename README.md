# Welt Teilen 4 (Mod für FTB Evolution 2)

Eure gemeinsame Welt liegt in einem **privaten** GitHub-Repository. Wer eingeladen ist, holt sie sich mit dem Mod,
spielt, und danach lädt der Mod den neuen Stand wieder hoch. Ihr spielt **abwechselnd** oder **zusammen**.

Zusammen spielen (ab 4.5.0): In der Welt ESC drücken und **Für Freunde öffnen** klicken. Die anderen klicken im
GitHub-Menü auf **Beitreten**. Die PCs verbinden sich direkt und verschlüsselt, ohne Portfreigabe. Die Adressen
tauschen sie über das private Repository aus. Lässt ein Anschluss das nicht zu, meldet der Mod das.

Es können mehrere Freunde mitmachen, alle Eingeladenen dürfen hochladen.

Website mit Download, Anleitung und Video: <https://raketenbomber.github.io/welt-teilen/>

## Alle
1. `weltteilen-4.5.0.jar` in den `mods`-Ordner legen, ältere `weltteilen`-Dateien löschen.
2. Einzelspieler → unten **GitHub**. Der Mod führt durch [Konto](https://github.com/signup) und
   [Token](https://github.com/settings/tokens/new?scopes=repo&description=Welt%20Teilen%20Mod) (Haken bei `repo` ist gesetzt).
   Token kopieren, **Einfügen**. Mit der GitHub CLI (`gh auth login`) ist kein Token nötig.

## Automatische Updates
Ab 4.1.0 sucht der Mod beim Start nach einer neuen Version in den Releases von `raketenbomber/welt-teilen`, prüft die
Prüfsumme und legt sie in den `mods`-Ordner. Aktiv wird sie beim nächsten Start, die alte Datei wird dann gelöscht.
Ab 4.4.0 kann eine Nachricht in Discord zeigen, wer gerade spielt, seit wann und wie lange die letzte Runde war:
in Discord einen Webhook für den Kanal erstellen, URL kopieren, im GitHub-Menü auf **Discord** und **Einfügen** klicken.
Ab 4.3.0 zeigt das GitHub-Menü oben links Version und Update-Status, dazu kommt eine Einblendung.
Es werden nur Versionen mit derselben ersten Zahl (4.x) geholt. Abschalten: `"autoUpdate": false` in
`C:\Users\<du>\.weltteilen\config.json`.

## Welt teilen
**Anlegen** (privates Repository) → **Hochladen** (vorher eine Kopie machen) → **Einladen** (GitHub-Name des Freundes).

## Mitspielen
GitHub-Namen verschicken → **Neu laden** → **Annehmen** → **Spielen**. Einladung schon im Browser angenommen? Dann **Öffnen**.

Falsches Repository oder leere Liste? **Wechseln** → **Öffnen**. Zum Mitspielen nicht auf **Anlegen** klicken.

## Gut zu wissen
- Jeder hat sein eigenes Inventar und seine eigene Position.
- Nach dem ersten Upload werden nur geänderte Dateien übertragen. Die letzten 3 Stände bleiben auf GitHub.
- Vor dem Ersetzen wird die alte Welt nach `weltteilen/backups` verschoben.
- **Entsperren** nur benutzen, wenn der andere wirklich nicht mehr spielt, z. B. nach einem Absturz.
- In öffentliche Repositorys lädt der Mod nichts hoch, weil die Welt unverschlüsselt ist.
- Das Token liegt unverschlüsselt in `C:\Users\<du>\.weltteilen\config.json`. Gib es niemandem.

