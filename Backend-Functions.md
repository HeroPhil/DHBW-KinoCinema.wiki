In diesem Dokument werden die einzelnen Cloud-Functions erläutert. Die Erklärungen sollten dabei eine Funktionsbeschreibung, eine Attributsbeschreibung und die Verwendung im Frondend umfassen.

## Cloud-Functions-Verzeichnis
### database-getDocumentByID

### database-setDocumentByID

### database-updateDocumentByID

### database-getAllMovies

### database-getMovieByID

### database-getTopMovies(amount)

* **Funktionsbeschreibung:**
Mit der `getTopMovies(amount)` Funktion können die Filme mit der höchsten `priority` abgefragt werden.  

* **Attributsbeschreibung:**
Als Attribut muss ein Integer mitgegeben werden. Eine Zahl als String ist auch möglich, da das Attribut anschließend als Integer geparsed wird. Das Attribut an wie viele Filme man erhalten möchte. Hierbei handelt es sich dann um die n höchstbewertesten Filme in der Datenbank.

* **Verwendung im Frontend:**
`const param = {amount: 3}; let movies = await firebase.functions().httpsCallable('database-getTopMovies')(param);`


### database-getAllScreenings
