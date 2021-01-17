# Frontend

## Struktur
Die für die Webseite notwendigen Dateien liegen im "public" Ordner. Innerhalb von diesem sind die einzelnen Seiten in respektive Unterordner sortiert damit eine übersichtliche Struktur herrscht. In einem solchen Unterordner befinden sich jeweils eine html, css und javascript datei speziell für die jeweilige Seite. Zusätzlich zu diesen existieren im "public" Ordner globale .css und .js Dateien, welche auf allen/den meisten Seiten eingebunden werden, mit dem ziel Redundanzen zu vermeiden.
* **account**: Anmelde-Maske
* **admin**: Seite zum hinzufügen von Inhalten durch den Administrator der Seite
* **booking**: Ticketbuchung
* **confirmation**: Buchungsbestätigung
* **icons**: verwendete Icons, svg, png
* **index**: Startseite unserer Website, wichtige Filme im Rondell andere nach Kategorie sortiert
* **info**: Allgemeine Informationen zu unserem Kino
* **movie**: Informationen zu einem Film
* **search**: Filmsuche
* **snippets**: Grundgerüst für den Aufbau einer Seite
* **user**: Profilseite

## Import Stuff
Neben der erwähnten Unterordner-"public"-Struktur für css und js, existiert ein zusätzlicher Ordner "snippets" in dem html Ausschnitte gelagert sind, welche auf den anderen Seiten importiert werden. Dazu zählen beispielsweise die NavigationBar und der Header, welche auf allen Seiten existieren und zur Vermeidung von Redundanz in "snippets" ausgelagert sind.

## Dynamischer Inhalt
Bei den inhaltlichen Container, welche Content aus dem Backend beziehen, existiert zunächst lediglich ein Placeholder-Element, dessen Content "onLoad" dynamisch mit Hilfe der Backend-Funktionen geladen und in dynamisch kreierten Elementen angezeigt wird.

## Styling
Die verwendeten Design Farben sind als Variablen in der global.css gespeichert, damit ein einheitliches Farbschema und einfache Bearbeitung erfolgen kann. "Zusätzlich ermöglicht es das einfache Verwenden von verschiedenen "Themes" welche lediglich die Werte der Variablen verändern müssen."
