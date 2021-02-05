# Struktur
Das Backend besteht aus 2 Verzeichnissen. Das `/src` und das `/test`-Verzeichnis. Im Folgendne werden die Inhalte dieser Verzeichnisse erläutert.

## /src
In diesem Verzeichnis werden die firebase Umgebungsvariablen initialisiert.

### /src/database
In diesem Verzeichnis liegt der Hauptteil des source-codes.
* admin.ts
  * Hier findet eine Initialisierung der firebaseApp statt.
* basics.ts
  * Die Basics-Datei enthält Funktionen für den Zugriff auf die Datenbank, die häufig wiederverwendet werden.
* hall.ts
  * Die hall-Datei enthält den Konstruktor für und alle Funktionen rund um die Vorstellungsräume. 
* index.ts
  * Die index-Datei enthält eine Aufruf-Routine für alle Cloud-Functions, die vom Frontend aufgerufen werden können. 
* movies.ts
  * Die movies-Datei enthält den Konstruktor für und alle Funktionen rund um die Filme. 
* rowType.ts
  * Die rowType-Datei enthält den Konstruktor für und alle Funktionen rund um die Sitzreihen. 
* screenings.ts
  * Die screenings-Datei enthält den Konstruktor für und alle Funktionen rund um die Vorstellungen. 
* tickets.ts
  * Die tickets-Datei enthält den Konstruktor für und alle Funktionen rund um die Tickets. 
* users.ts
  * Die users-Datei enthält den Konstruktor für und alle Funktionen rund um die User. 

### /src/logic
In diesem Verzeichnis liegt die Business-Logik der Systems. Das `/src/database`-Verzeichnis umfasst hauptsächlich die Interaktionen mit der Datenbank und die Aufbereitung von Daten. Die Logik ist in das `/src/logic`-Verzeichnis ausgelagert.

* auth.ts
  * Die tickets-Datei enthält den Konstruktor für und alle Funktionen rund um die Tickets. 
* row.ts
  * Die users-Datei enthält den Konstruktor für und alle Funktionen rund um die User. 
* row.ts
  * Die users-Datei enthält den Konstruktor für und alle Funktionen rund um die User. 

## /test

### /test/database
### /test/logic