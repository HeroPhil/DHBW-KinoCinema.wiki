In diesem Dokument werden die einzelnen Cloud-Functions erläutert. Die Erklärungen sollten dabei eine Funktionsbeschreibung, eine Attributsbeschreibung und die Verwendung im Frondend umfassen.

## Cloud-Functions-Verzeichnis

### database-getAllMovies
### 
### 
exports.getDocumentByID = functions.https.onCall((data, context) => {
    return databaseBasics.getDocumentByID(data.id);
});

exports.setDocumentByID = functions.https.onCall((data, context) => {
    return databaseBasics.setDocumentByID(data.id, data.data);
});

exports.updateDocumentByID = functions.https.onCall((data, context) => {
    return databaseBasics.updateDocumentByID(data.id, data.data);
});

exports.getAllMovies = functions.https.onCall((data, context) => {
    return databaseMovies.getAllMovies();
});

exports.getMovieByID = functions.https.onCall((data, context) => {
    return databaseMovies.getMovieByID(data.id);
});

exports.getTopMovies = functions.https.onCall((data, context) => {
    return databaseMovies.getTopMovies(data.amount);
});

exports.getAllScreenings = functions.https.onCall((data, context) => {
    return databaseScreenings.getAllScreenings(data.sublevel || 0);
});