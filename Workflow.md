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

## Software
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
