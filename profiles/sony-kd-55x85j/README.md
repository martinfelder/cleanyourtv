# Sony BRAVIA KD-55X85J

Dieses Launcher-Profil übernimmt die Sony-TV-App aus den [Erfahrungsberichten zur Plattform BRAVIA 4K VH2](../../examples/sony-bravia-4k-vh2/debloat.txt). Über **Eingänge** erreichst du die vom Fernseher gemeldeten HDMI-Quellen und Live-TV. Nach einem Neustart wechselt CleanYourTV einmal automatisch auf HDMI 2 zur Quickline-Box. Die erste Kachel **Quickline TV** öffnet denselben Eingang. Auf diesem KD-55X85J meldet Sony dafür den Eingang `ExternalTvInputService/HW3`. Bild und Ton der Quickline-Box wurden an diesem Anschluss bestätigt.

## Profil anwenden

Voraussetzung sind der installierte CleanYourTV-Launcher und die eingerichteten Projektwerkzeuge. Die [deutsche Anleitung](../../README.de.md) beschreibt die Einrichtung. Führe die Befehle auf deinem Mac im Hauptverzeichnis dieses Forks aus.

1. Prüfe über die am Fernseher bestätigte ADB-Verbindung die Firmware und die Sony-TV-App. Ersetze den Platzhalter durch die IP-Adresse deines Fernsehers.

   ```sh
   export TV_HOST='<TV-IP>'
   tools/venv/bin/python -I tools/tv.py --probe
   tools/venv/bin/python -I tools/tv.py 'pm path com.sony.dtv.tvx'
   ```

   Die letzte Abfrage sollte einen Pfad mit `package:` liefern. Bei leerer Ausgabe oder einem Fehler ist die Zuordnung der Tuner-App auf dieser Firmware offen.

2. Wenn die App vorhanden ist, übertrage das Profil. Es ersetzt ein eventuell aktives Theme. Hebe dessen lokalen Ordner auf, falls du es wieder verwenden möchtest.

   ```sh
   tools/theme.sh profiles/sony-kd-55x85j
   ```

3. Öffne **Eingänge** im Launcher, wähle einen belegten HDMI-Anschluss und anschließend **Live-TV**. Prüfe mit der Sony-Fernbedienung auch die Home- und die Eingangstaste. Das Profil deaktiviert keine Pakete und belegt keine Tasten um.

Für die eingebauten Launcher-Einstellungen verwende `tools/theme.sh --reset`. Ein vorheriges Theme kannst du mit `tools/theme.sh` und dessen Ordner erneut übertragen. Die Paketliste anderer VH2-Geräte dient als Referenz für eine spätere, separat gewählte Bereinigung.

## HDMI 2 beim Aufwachen aus dem Standby wiederherstellen

Für den Standby installiert dieser Fork das Zusatzmodul **Open on wake** mit einem eigenen Befehl. Das Modul speichert den HDMI-Eingang auf dem Fernseher. Verwende den Branch `sony-kd-55x85j`, öffne das Hauptverzeichnis des Forks und setze `TV_HOST` wie in Schritt 1. Zum Bauen brauchst du JDK 17 und das Android SDK 34. Auf dem für diesen Sony eingerichteten Mac liegen beide unter den folgenden Homebrew-Pfaden.

```sh
export JAVA_HOME=/opt/homebrew/opt/openjdk@17
export ANDROID_HOME=/opt/homebrew/share/android-commandlinetools
addons/wake-app/build-and-install.sh \
  --app com.sony.dtv.tvx \
  --link 'content://android.media.tv/passthrough/com.sony.dtv.tvinput.external%2F.ExternalTvInputService%2FHW3'
```

Das Skript baut das Modul, installiert es auf dem Sony und startet den Dienst, der beim Aufwachen HDMI 2 öffnet. Wenn das Modul schon eingerichtet war, prüfe in **Open on wake**, ob der Schalter eingeschaltet ist und die Wartezeit auf **0 Sekunden** steht.

**Funktionstest:** Schalte die Quickline-Box ein und öffne auf dem Sony den CleanYourTV-Startbildschirm. Versetze den Fernseher mit einem kurzen Druck auf die Ein/Aus-Taste in den Standby und schalte ihn nach einigen Sekunden wieder ein. Das Quickline-Bild sollte ohne Tastendruck zur Quellenwahl erscheinen. Auf diesem KD-55X85J wurde der Wechsel vom Startbildschirm über Standby zu HDMI 2 am aktiven Sony-Eingang `ExternalTvInputService/HW3` bestätigt.

Zum Abschalten der Standby-Automatik öffne **Open on wake** auf dem Fernseher und schalte die Funktion aus. Der Start nach einem vollständigen Neustart wird separat über `boot_to_live_tv` im Launcher-Profil gesteuert. [Anleitung zum Zusatzmodul](../../addons/wake-app/README.md)

## Persönliche App-Bereinigung erneut anwenden

Die [Paketliste für diesen Sony](debloat.txt) enthält die 14 auf diesem Gerät bewusst deaktivierten Pakete. Setze `TV_HOST` wie in Schritt 1 und führe im Hauptverzeichnis des Forks folgenden Befehl aus, etwa nach einem Werksreset:

```sh
tools/disable.sh profiles/sony-kd-55x85j/debloat.txt
```

Nach einem Firmware-Update kannst du zuerst prüfen, welche Pakete wieder aktiviert wurden:

```sh
tools/venv/bin/python -I tools/check.py profiles/sony-kd-55x85j/debloat.txt com.google.android.apps.tv.launcherx
```

Um eine mit dieser Liste ausgeführte Bereinigung rückgängig zu machen, behalte das vom Skript auf dem Mac unter `~/.cleanyourtv/` gespeicherte Wiederherstellungsprotokoll und verwende dieselbe Liste:

```sh
tools/restore.sh profiles/sony-kd-55x85j/debloat.txt
```
