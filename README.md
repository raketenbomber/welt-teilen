# Welt Teilen 4 (Mod für FTB Evolution 2)

Eure gemeinsame Welt liegt in einem **privaten** GitHub-Repository. Wer eingeladen ist, holt sie sich mit dem Mod,
spielt, und danach lädt der Mod den neuen Stand wieder hoch. Ihr spielt **abwechselnd** oder **zusammen**.

Zusammen spielen (ab 4.5.0): In der Welt ESC drücken und **Für Freunde öffnen** klicken. Die anderen klicken im
GitHub-Menü auf **Beitreten**. Die PCs verbinden sich direkt und verschlüsselt, ohne Portfreigabe. Die Adressen
tauschen sie über das private Repository aus. Lässt ein Anschluss das nicht zu, meldet der Mod das.

Host-Übergabe (ab 4.9.0): Geht der Host über ESC ins Hauptmenü, übernimmt automatisch, wer am längsten dabei ist. Wer rausgeflogen oder gegangen ist, wird übersprungen (ab 4.19.1). Die
anderen laufen so lange in der Welt weiter (ab 4.18.0), beim Wechsel steht das Bild mit vielen Mods bis zu einer Minute still, das ist normal. Bauen, Kisten und Chat
gehen erst danach wieder. Der alte Host lässt das Spiel offen, bis die
Übergabe fertig ist. Bei einem Absturz oder beim Schließen mit dem X gibt es keine Übergabe.

Es können mehrere Freunde mitmachen, alle Eingeladenen dürfen hochladen.

Website mit Download, Anleitung und Video: <https://raketenbomber.github.io/welt-teilen/>

## Alle
1. `weltteilen-4.19.1.jar` in den `mods`-Ordner legen, ältere `weltteilen`-Dateien löschen.
2. Einzelspieler → unten **GitHub**. Der Mod führt durch [Konto](https://github.com/signup) und
   [Token](https://github.com/settings/tokens/new?scopes=repo&description=Welt%20Teilen%20Mod) (Haken bei `repo` ist gesetzt).
   Token kopieren, **Einfügen**. Mit der GitHub CLI (`gh auth login`) ist kein Token nötig.

## Automatische Updates
Ab 4.1.0 sucht der Mod beim Start nach einer neuen Version in den Releases von `raketenbomber/welt-teilen`, prüft die
Prüfsumme und legt sie in den `mods`-Ordner. Die alte Datei wird beim nächsten Start gelöscht.
Ab 4.8.0 übernimmt die neue Version ohne Neustart, sobald du im Startbildschirm bist, mit Ladebalken oben. Gesucht wird
beim Start, alle zehn Minuten und beim Zurückkommen in den Startbildschirm. Ändert sich der feste Teil (Radio, Blöcke),
gilt die neue Version erst ab dem nächsten Start.
Eine Nachricht in Discord zeigt, wer gerade spielt und wie lange schon, dazu die letzte Runde und die Spielzeiten pro
Woche und insgesamt (ab 4.19.0). Meldungen über neue Versionen verschwinden dort nach etwa 4 Stunden:
in Discord einen Webhook für den Kanal erstellen, URL kopieren, im GitHub-Menü auf **Discord** und **Einfügen** klicken.
Ab 4.15.0 stehen dort auch der Host und alle, die mit dabei sind. Startet jemand eine neue Mod-Version zum ersten Mal,
kommt einmal eine Nachricht mit den Neuerungen (Texte in `News.java`).
Ab 4.3.0 zeigt das GitHub-Menü oben links Version und Update-Status, dazu kommt eine Einblendung.
Ab 4.13.0 legt der Mod die kleine Datei `weltteilen-start.jar` in den `mods`-Ordner. Sie sucht und lädt neue Versionen, bevor
NeoForge die Mods einliest, ein Start genügt also immer. Ohne Internet startet das Spiel ganz normal. Wer eine ältere Version hat
als der Host oder die Welt, bekommt eine klare Meldung statt eines Verbindungsabbruchs.
Es werden nur Versionen mit derselben ersten Zahl (4.x) geholt. Abschalten: `"autoUpdate": false` in
`C:\Users\<du>\.weltteilen\config.json`.

## Baustellenradio (ab 4.6.0)
Rezept (H = beliebiger Baumstamm):

    H  Notenblock     H
    H  Diamantblock   H
    H  Redstoneblock  H

Hinstellen, Rechtsklick, Sender oder eigene MP3-/OGG-Datei wählen (höchstens 30 MB, Ordner `radio-musik` in der Instanz).
Eigene Lieder schickt der Mod an die Mitspieler in der Nähe, Sender lädt jeder PC selbst. Der Klang wird mit der
Entfernung leiser, Wände dämpfen, Räume und Höhlen hallen. Lautstärke und Equalizer gelten für alle.
Ab 4.7.0 spielt es auch in der Hand, in der Zweithand und auf dem Rücken (Rücken-Platz von Curios). Menü: **Alt + M** oder
Rechtsklick in die Luft. Aus der Zweithand hinstellen: Schleichen + Rechtsklick. Weggesteckt ist es still.
Radios anderer nur für sich leiser stellen oder stummschalten: **Alt + M**, mit eigenem Radio dort auf **Mitspieler**.
Alle brauchen 4.7.0. Wer die Welt mit einer älteren Version öffnet, kann damit die Radios darin löschen.
Lieder abgleichen (ab 4.10.0): Der Ordner `radio-musik` wird alle fünf Minuten über das private Repo abgeglichen (Release
`weltteilen-musik`), mit einem Unterordner pro Spieler und einer Nachricht im Chat. Gelöschte Lieder kommen nicht wieder,
bleiben aber bei den anderen. Abschalten: `"shareSongs": false` in `config.json`. Im Radio wählst du alle Lieder,
die von einem Spieler oder eigene Playlists (gespeichert in `config/weltteilen-playlists.json`), dazu gibt es eine Suche. Lieder blenden ineinander über.

Der MP3-Decoder ist JLayer 1.0.1 (LGPL), Hinweise liegen im Jar unter `META-INF`.

## Welt teilen
**Anlegen** (privates Repository) → **Hochladen** (vorher eine Kopie machen) → **Einladen** (GitHub-Name des Freundes).

## Mitspielen
GitHub-Namen verschicken → **Neu laden** → **Annehmen** → **Spielen**. Einladung schon im Browser angenommen? Dann **Öffnen**.

Falsches Repository oder leere Liste? **Wechseln** → **Öffnen**. Zum Mitspielen nicht auf **Anlegen** klicken.

## Backups (ab 4.14.0)

- Beim Spielen lädt der Mod alle 5 Minuten ein Backup zu GitHub hoch, aber nur, was sich geändert hat (höchstens 1 MB pro
  Sekunde, damit niemand laggt). Unten links im Pausenmenü steht, wann das letzte war.
- Zurück geht es im GitHub-Menü bei der Welt: **Backups**, dann **Wiederherstellen**. Der Stand gilt danach für alle.
- Nach einem Absturz ist die Welt noch gesperrt: erst **Entsperren**, dann **Backups**.
- Es bleiben alle Backups der letzten Stunde, davor eins pro halbe Stunde. Nach drei weiteren Uploads der Welt werden sie
  gelöscht.

## Gut zu wissen
- Jeder hat sein eigenes Inventar und seine eigene Position.
- Nach dem ersten Upload werden nur geänderte Dateien übertragen. Die letzten 3 Stände bleiben auf GitHub.
- Vor dem Ersetzen wird die alte Welt nach `weltteilen/backups` verschoben.
- **Entsperren** nur benutzen, wenn der andere wirklich nicht mehr spielt, z. B. nach einem Absturz.
- In öffentliche Repositorys lädt der Mod nichts hoch, weil die Welt unverschlüsselt ist.
- Das Token liegt unverschlüsselt in `C:\Users\<du>\.weltteilen\config.json`. Gib es niemandem.

## Selbst bauen
```powershell
powershell -ExecutionPolicy Bypass -File build.ps1
```
Frühere Versionen liegen in `archiv` (v3 = Variante mit Passwort).

Neue Version veröffentlichen: Nummer in `build.ps1` und `neoforge.mods.toml` erhöhen, bauen, die Jar als `weltteilen-X.Y.Z.jar`
an ein neues Release (latest) hängen. Für eine andere Minecraft-Version die erste Zahl erhöhen.

## DJ-Pult (ab 4.11.0)

Rezepte (je von oben nach unten): **CDJ** Eisenbarren/Leuchtstein/Eisenbarren, Diamant/Plattenspieler/Diamant,
Eisenbarren/Verstärker/Eisenbarren. **DJ-Mischpult** Eisenbarren/Komparator/Eisenbarren,
Notenblock/Diamantblock/Notenblock, Eisenbarren/Redstoneblock/Eisenbarren.

Bis zu sechs CDJs auf gleicher Höhe neben das Mischpult oder aneinander stellen. Rechtsklick auf Mischpult oder CDJ öffnet
alle Decks. Lieder kommen aus `radio-musik` (höchstens 30 MB und 12 Minuten). Tasten: 1 bis 6 Play, mit Umschalt Cue, mit
Strg Sync, mit Alt Kopfhörer, Pfeile links/rechts Crossfader, Leertaste Beat-Effekt. Alle brauchen 4.11.0: Wer die Welt mit
einer älteren Version öffnet, kann damit die Geräte darin löschen.

## Licht und Boxen (ab 4.12.0)

Mit dem **AUX-Stecker** erst auf Mischpult oder Radio klicken, dann auf Lampen und Boxen. Kabel gibt es keine. Ein Klick
verbindet alles Zusammenhängende, ein zweiter trennt es. Reichweite: 300 Blöcke.

- **LED-Streifen** und **Matrix-Display**: Muster, Farben, Text und Strobo im Mischpult unter „LICHT“ (Taste L). Am Radio unter „Licht“: Muster, Farbe und Helligkeit, „Text“ zeigt den Titel.
- **Lautsprecher**: drehen sich zu dir, mit leerer Hand neu ausrichten.
- **Raumlicht-LED-Streifen** (ab 4.17.0): immer an, färben den ganzen Raum. Leere Hand: nächste Farbe, Farbstoff: Farbe direkt wählen, Schleichen + Rechtsklick: drehen. Am AUX-Stecker flackern sie leicht mit der Musik.
- **Radio mit Geräten umstellen** (ab 4.18.0): Das Radio merkt sich, was mit dem AUX-Stecker verbunden ist. Abbauen, mitnehmen und innerhalb von 300 Blöcken wieder hinstellen, dann ist alles wieder verbunden. Unterwegs schweigen die Boxen.
- **Spotlight** (ab 4.17.0): Lichtkreis auf Boden, Wand oder Decke. Rechtsklick: Menü für Position, Größe, Farbe und Helligkeit. Farbstoff: Farbe direkt wählen. Am AUX-Stecker pulsiert es mit der Musik.
- **Subwoofer**: bis 3 mal 3 werden zu einer großen Box, ab 4.17.0 auch in der Decke (von unten dagegen klicken).

Alle brauchen 4.12.0, sonst können die neuen Blöcke aus der Welt verschwinden. Rezepte stehen auf der Website.
