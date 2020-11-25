In diesem Dokument werden die einzelnen Cloud-Functions erläutert. Die Erklärungen sollten dabei eine Funktionsbeschreibung, eine Attributsbeschreibung und die Verwendung im Frondend umfassen.

## Cloud-Functions-Verzeichnis
### database-getDocumentByID({id})
* **Funktionsbeschreibung:**
Mit der `getDocumentByID({id})` Funktion können einzelne Dokumente aus der Datenbank abgefragt werden.

* **Attributsbeschreibung:**
Als Attribut wird ein Objekt mitgegeben. Dieses Objekt beinhaltet den Datenbankpfad. Dieser kann über die Web-Konsole oder das [Datenmodell in der Dokumentation](https://github.com/HeroPhil/DHBW-KinoCinema/wiki/Data-model) eingesehen werden. 
> Im Folgenden sind die wichtigsten Pfade aufgelistet:
> * Die Filme liegen unter `/live/events/movies/{movie_id}`
> * Die Vorstellungen liegen unter `/live/events/screenings/{screening_id}`
> * Die Säle liegen unter `/live/infastructure/halls/{hall_id}`
> * Die Sitzreihentypen liegen unter `/live/infastructure/rowtypes/{rowtype_id}`

* **Verwendung im Frontend:**
```
function getName() {
    const sample_id = "/live/sample/path/id";
    const param = {id: sample_id};

    firebase.functions().httpsCallable('database-getDocumentByID')(param)
    .then(result => {
        console.log(result.data);
        eingabeData.value = result.data.name;
    });
}
```

### database-setDocumentByID({id, data{}})

* **Funktionsbeschreibung:**
Mit der `database-setDocumentByID({id, data{}})` Funktion können Dokumente in der Datenbank beschrieben werden.

* **Attributsbeschreibung:**
Als Attribut wird ein Objekt mitgegeben. Im Objekt müssen der Pfad, an dem die Daten eingefügt werden sollen, und der Datensatz mitgegeben werden.

* **Verwendung im Frontend:**
```
async function addName() {
    const samplePath = "/live/sample/path/id";
    const sampleData = "sampleName";
    const param = {
        id: samplePath,
        data: {
            name: sampleData
        }
    };

    await firebase.functions().httpsCallable('database-setDocumentByID')(param);
}
```

### database-updateDocumentByID({id, data{}})

* **Funktionsbeschreibung:**
Mit der `database-updateDocumentByID({id, data{}})` Funktion können Dokumente in der Datenbank überschrieben / geupdatet werden.

* **Attributsbeschreibung:**
Als Attribut wird ein Objekt mitgegeben. Im Objekt müssen der Pfad, an dem die Daten eingefügt werden sollen, und der Datensatz mitgegeben werden.

* **Verwendung im Frontend:**
```
async function updateName() {
    const samplePath = "/live/sample/path/id";
    const sampleData = "sampleName";
    const param = {
        id: samplePath,
        data: {
            name: sampleData
        }
    };
    await firebase.functions().httpsCallable('database-updateDocumentByID')(param);
}
```

### database-getAllMovies()

* **Funktionsbeschreibung:**
Mit der `database-getAllMovies()` Funktion kann der gesamte Datenbestand an Filmen abgefragt werden.

* **Attributsbeschreibung:**
Es werden ein leeres Objekt als Attribut übergeben.

* **Verwendung im Frontend:**
```
async function getMovies() {
    let ausgabeP = document.getElementById("ausgabe");

    ausgabeP.innerHTML = "";

    let movies = await firebase.functions().httpsCallable('database-getAllMovies')();
    console.log(movies);

    let ausgabeString = "";
    movies.data.forEach( movie => {
        console.log(movie);
        let content = movie.data;
        ausgabeString += "<b>" + content.name + "</b><br \\>" + content.description + "<br \\><hr \\>";
    });
    ausgabeP.innerHTML = ausgabeString;
}
```

### database-getMovieByID({id})

* **Funktionsbeschreibung:**
Mit der `getMovieByID({id})` Funktion kann ein Film über eine bestimmte `id` abgefragt werden.  

* **Attributsbeschreibung:**
Als Attribut wird ein Objekt mitgegeben. Im Objekt muss die id des Films mitgegeben werden.

* **Verwendung im Frontend:**
```
async function getOneMovie() {
    const sample_id = "2q0KTjjgsK2RNRg65OX6";
    const param = {id: sample_id};

    firebase.functions().httpsCallable('database-getMovieByID')(param)
        .then(result => {
            console.log(result.data);
        });
}
```

### database-getTopMovies({amount})

* **Funktionsbeschreibung:**
Mit der `getTopMovies({amount})` Funktion kann eine bestimmte Anzahl an Filmen mit der höchsten `priority` abgefragt werden.  

* **Attributsbeschreibung:**
Als Attribut wird ein Objekt mitgegeben. Im Objekt muss ein Integer mitgegeben werden. Eine Zahl als String ist auch möglich, da das Attribut anschließend als Integer geparsed wird. Das Attribut gibt an wie viele Filme man erhalten möchte. Hierbei handelt es sich dann um die n höchstbewerteten Filme in der Datenbank.

* **Verwendung im Frontend:**
```
async function getTopMovies() {
    const sampleAmount = 3;
    const param = {amount: sampleAmount};

    let movies = await firebase.functions().httpsCallable('database-getTopMovies')(param);

    console.log(movies);

    let ausgabeString = "";
    movies.data.forEach( movie => {
        let content = movie.data;
        ausgabeString += "<b>" + content.name + "</b><br \\>" + content.description + "<br \\><hr \\>";
    });
    console.log(ausgabeString);
}
```

### database-getAllScreenings({_\<since\>_, _\<sublevel\>_})

* **Funktionsbeschreibung:**
Mit der `getAllScreenings({<since>, <sublevel>})` Funktion können alle Vorstellungen abgefragt werden.

* **Attributsbeschreibung:**
Als Attribut wird ein Objekt mitgegeben. Im Objekt können hierbei zwei Werte mitgeben. Diese sind beide **optional** und werden wenn nicht anders übergeben mit dem Wert 0 verarbeitet. Das `sublevel` Attribut ermöglicht die Abfrage der Referenzen in einem Vorstellungs-Objekt. Der Integer gibt die `sublevel` an, die ebenfalls abgefragt werden sollen. So lassen sich beispielsweise direkt Informationen über den Film, der in einer Vorstellung referenziert wird, ermitteln. Das `since` Attribut ermöglicht die Abfrage von Vorstellungen seit einem bestimmten Zeitpunkt. Standartmäßig werden alle Vorstellungen seit dem 1. Jan. 1970 00:00 (UTC) abgefragt, da dieser Zeitpunkt den Wert 0 im `since` Attribut darstellt. Für den jetzigen Zeitpunkt sind die Sekunden seit diesem Zeitpunkt (1. Jan. 1970) anzugeben. Ein entsprechendes Beispiel hierfür kann dem folgenden Stichpunkt entnommen werden.

* **Verwendung im Frontend:**
```
async function getAllScreenings() {
    const sampleSublevel = 4;
    const date = Math.floor(Date.now() / 1000);
    const param = {
        sublevel: sampleSublevel,
        since: date
    };

    let screenings = await firebase.functions().httpsCallable('database-getAllScreenings')(param);

    console.log(screenings);
}
```

### getScreeningsOfMovieByID({id, _\<since\>_, _\<sublevel\>_})

* **Funktionsbeschreibung:**
Mit der `getScreeningsOfMovieByID({id, <since>, <sublevel>})` Funktion können alle Vorstellungen eines bestimmten Films abgefragt werden.

* **Attributsbeschreibung:**
Als Attribut wird ein Objekt mitgegeben. Im Objekt muss die `id` eines Films mitgegeben werden.
Als weitere Attribute können im Objekt zwei Werte mitgeben. Diese sind beide **optional** und werden wenn nicht anders übergeben mit dem Wert 0 verarbeitet. Das `sublevel` Attribut ermöglicht die Abfrage der Referenzen in einem Vorstellungs-Objekt. Der Integer gibt die `sublevel` an, die ebenfalls abgefragt werden sollen. So lassen sich beispielsweise direkt Informationen über den Film, der in einer Vorstellung referenziert wird, ermitteln. Das `since` Attribut ermöglicht die Abfrage von Vorstellungen seit einem bestimmten Zeitpunkt. Standartmäßig werden alle Vorstellungen seit dem 1. Jan. 1970 00:00 (UTC) abgefragt, da dieser Zeitpunkt den Wert 0 im `since` Attribut darstellt. Für den jetzigen Zeitpunkt sind die Sekunden seit diesem Zeitpunkt (1. Jan. 1970) anzugeben. Ein entsprechendes Beispiel hierfür kann dem folgenden Stichpunkt entnommen werden.

* **Verwendung im Frontend:**
```
async function getScreeningsOfMovie() {
    const sample_id = "2q0KTjjgsK2RNRg65OX6";
    const sampleSublevel = 4;
    const date = Math.floor(Date.now() / 1000);
    const param = {
        id: sample_id,
        sublevel: sampleSublevel,
        since: date
    };

    let screenings = await firebase.functions().httpsCallable('database-getScreeningsOfMovieByID')(param);

    console.log(screenings);
} 
```

***

Template:

### 

* **Funktionsbeschreibung:**

* **Attributsbeschreibung:**

* **Verwendung im Frontend:**
```

```