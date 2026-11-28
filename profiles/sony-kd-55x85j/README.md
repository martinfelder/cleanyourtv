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
