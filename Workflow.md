## Abhängigkeiten
* clang
* cppcheck
* doxygen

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

Bauen (Programm und Doxygen):
```
scons
```

Code checking:
```
./check-code.sh
```

Programm ausführen:
```
./kislab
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
  * Code: Lowercase + .hh/.cc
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

Aufräumen:
```
./clean.sh
```
