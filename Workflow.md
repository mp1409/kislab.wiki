## Abhängigkeiten
* [Arduino-IDE](https://www.arduino.cc/en/Main/Software)
* cppcheck
* doxygen

### Julia
Wird zum Erzeugen der Plots verwendet.
Alle Befehle im Ordner `<Repo>/laborbericht` ausführen.

#### Installation über Skript
`./install_julia.sh`

#### Installation über Paketmanager
Paket `julia` über Paketverwaltung der Distribution (z. B. Fedora, Arch Linux).

Dann zusätzliche Pakete installieren:
```
./install_julia_pkgs.sh
```

## Auschecken
```
git clone git@github.com:mp1409/kislab.git
```

Optional:
```
git clone git@github.com:mp1409/kislab.wiki.git
```

## Software bauen
Alle Befehle im Ordner `<Repo>/code`.

Bauen über [Arduino IDE](https://www.arduino.cc/en/Main/Software):
* IDE starten
* Datei->Öffnen von `<Repo>/code/kislab/kislab.ino`
* "Überprüfen" klicken

Nützliche Settings (Datei->Voreinstellungen) für die IDE:
* Compiler-Warnungen: `Alle`
* Externen Editor verwenden (Dann Datei parallel in externen Editor öffen, Arduino-Fenster aktualisiert automatisch beim Speichern mit anderem Editor)

Alternativ auch über Build-Script:
```
./build.sh
```

Zusätzlich exisitiert noch ein [CI-System](https://travis-ci.org/mp1409/kislab) (führt effektiv den "Überprüfen"-Schritt der IDE aus).

Code checking:
```
./check-code.sh
```

Dokumentation bauen (liegt unter `<Repo>/code/doc/index.html`):
```
build-doc.sh
```

Aufräumen:
```
./clean.sh
```

## Code conventions
* Filenames:
  * Code: Lowercase + .h/.cc/.ino
  * Laborbericht: Uppercase + .tex
* Tabs not spaces ;-)
* Make doxygen happy
* Headerfiles in passenden Subdirs
* Branch "master" sollte immer bauen (Branches für neue Features)
* Doxygen-Tag "file" ohne Dateiname (geht auch so)
* Kein Doxygen-Tag "author" (waren sowieso alles alle ;-)

## Laborbericht bauen
Alle Befehle im Ordner `<Repo>/laborbericht`.

Bauen:
```
./build.sh
```
Alternativ ohne Plots (mit dauert relativ lange):
```
./build_withoutplots.sh
```

Aufräumen:
```
./clean.sh
```
