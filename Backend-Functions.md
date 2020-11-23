In diesem Dokument werden die einzelnen Cloud-Functions erläutert. Die Erklärungen sollten dabei eine Funktionsbeschreibung, eine Attributsbeschreibung und die Verwendung im Frondend umfassen.

## Cloud-Functions-Verzeichnis
### database-getDocumentByID
* **Funktionsbeschreibung:**

* **Attributsbeschreibung:**

* **Verwendung im Frontend:**
```

```

### database-setDocumentByID

* **Funktionsbeschreibung:**

* **Attributsbeschreibung:**

* **Verwendung im Frontend:**
```

```

### database-updateDocumentByID

* **Funktionsbeschreibung:**

* **Attributsbeschreibung:**

* **Verwendung im Frontend:**
```

```

### database-getAllMovies

* **Funktionsbeschreibung:**

* **Attributsbeschreibung:**

* **Verwendung im Frontend:**
```

```

### database-getMovieByID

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

### database-getAllScreenings

* **Funktionsbeschreibung:**
Mit der `getAllScreenings()` Funktion können alle Vorstellungen abgefragt werden.

* **Attributsbeschreibung:**
Als Attribut kann man hierbei ein Integer mitgeben. Dieser ist optional und ermöglicht die Abfrage der Referenzen in einem Vorstellungs-Objekt. Der Integer gibt die `sublevel` an, die ebenfalls abgefragt werden sollen. So lassen sich beispielsweise direkt Informationen über den Film, der in einer Vorstellung referenziert wird, ermitteln.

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