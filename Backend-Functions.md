In diesem Dokument werden die einzelnen Cloud-Functions erläutert. Die Erklärungen sollten dabei eine Funktionsbeschreibung, eine Attributsbeschreibung und die Verwendung im Frondend umfassen.

## Cloud-Functions-Verzeichnis
### database-getDocumentByID(id)
* **Funktionsbeschreibung:**
Mit der `getDocumentByID(id)` Funktion können einzelne Dokumente aus der Datenbank abgefragt werden.

* **Attributsbeschreibung:**
Als Attribut wird der Pfad mitgegeben. Dieser kann über die Web-Konsole eingesehen werden. 
> Im Folgenden sind die wichtigsten Pfade aufgelistet:
> * Die Filme liegen unter `/live/events/movies/{movieID}`
> * Die Vorstellungen liegen unter `/live/events/screenings/{screeningID}`
> * Die Säle liegen unter `/live/infastructure/halls/{hallID}`
> * Die Sitzreihentypen liegen unter `/live/infastructure/rowtypes/{rowtypeID}`

* **Verwendung im Frontend:**
```
function getName() {
    const sampleID = "/live/sample/path/id";
    const param = {id: sampleID};

    firebase.functions().httpsCallable('database-getDocumentByID')(param)
    .then(result => {
        console.log(result.data);
        eingabeData.value = result.data.name;
    });
}
```

### database-setDocumentByID(id, data{})

* **Funktionsbeschreibung:**
Mit der `database-setDocumentByID(id, data{})` Funktion können Dokumente in der Datenbank beschrieben werden.

* **Attributsbeschreibung:**
Als Attribute müssen der Pfad, an dem die Daten eingefügt werden sollen, und der Datensatz mitgegeben werden.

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

### database-updateDocumentByID(id, data{})

* **Funktionsbeschreibung:**
Mit der `database-updateDocumentByID(id, data{})` Funktion können Dokumente in der Datenbank überschrieben / geupdatet werden.

* **Attributsbeschreibung:**
Als Attribute müssen der Pfad, an dem die Daten eingefügt werden sollen, und der Datensatz mitgegeben werden.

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
Es werden keine Attribute übergeben.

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

### database-getMovieByID(id)

* **Funktionsbeschreibung:**
Mit der `getMovieByID(id)` Funktion kann ein Film über eine bestimmte `id` abgefragt werden.  

* **Attributsbeschreibung:**
Als Attribut muss die id des Films mitgegeben werden.

* **Verwendung im Frontend:**
```
async function getOneMovie() {
    const sampleID = "2q0KTjjgsK2RNRg65OX6";
    const param = {id: sampleID};

    firebase.functions().httpsCallable('database-getMovieByID')(param)
        .then(result => {
            console.log(result.data);
        });
}
```

### database-getTopMovies(amount)

* **Funktionsbeschreibung:**
Mit der `getTopMovies(amount)` Funktion kann eine bestimmte Anzahl an Filmen mit der höchsten `priority` abgefragt werden.  

* **Attributsbeschreibung:**
Als Attribut muss ein Integer mitgegeben werden. Eine Zahl als String ist auch möglich, da das Attribut anschließend als Integer geparsed wird. Das Attribut gibt an wie viele Filme man erhalten möchte. Hierbei handelt es sich dann um die n höchstbewertesten Filme in der Datenbank.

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

### database-getAllScreenings(_\<sublevel\>_)

* **Funktionsbeschreibung:**
Mit der `getAllScreenings(_\<sublevel\>_)` Funktion können alle Vorstellungen abgefragt werden.

* **Attributsbeschreibung:**
Als Attribut kann man hierbei ein Integer mitgeben. Dieser ist **optional** und ermöglicht die Abfrage der Referenzen in einem Vorstellungs-Objekt. Der Integer gibt die `sublevel` an, die ebenfalls abgefragt werden sollen. So lassen sich beispielsweise direkt Informationen über den Film, der in einer Vorstellung referenziert wird, ermitteln.

* **Verwendung im Frontend:**
```
async function getAllScreenings() {
    const sampleSublevel = 4;
    const param = {sublevel: sampleSublevel};

    let screenings = await firebase.functions().httpsCallable('database-getAllScreenings')(param);

    console.log(screenings);
}
```

***

Template:

* **Funktionsbeschreibung:**

* **Attributsbeschreibung:**

* **Verwendung im Frontend:**
```

```