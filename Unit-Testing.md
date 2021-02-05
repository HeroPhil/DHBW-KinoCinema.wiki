# Unit-Testing

Zur Verbesserung der Software qualität sind Methoden mit logischen Algorithmen im Backend durch Unit-Tests abgesichert.
Unter `functions/test` finden sich in der selben Dateistruktur wie die Methoden unter `functions/src` die entsprechenden Tests.
Bei durchlaufen der [CICD-Pipeline](https://github.com/HeroPhil/DHBW-KinoCinema/wiki/About-this-Repo#cicd-pipline) werden all Backend Tests ausgeführt.

## Framework
Zur Ausführung der Tests werden die Frameworks `chai` und `mocha` verwendet.
Die assertion libary von `chai` wird durch den test runner von `mocha` mit `node.js` angewendet.

## Liste aller Tests

### Database
Database (!!!)
  * getMovieByID
      ✓ gets a Movie Object by a given ID
      
### Logik
> Testabdeckung der Logik Methoden beträgt **100%**

| Methoden Name | Test Bezeichnung |
| --- | --- |
|checkIfAnyLogin | should return an error if no user is logged in (checked via context)|
| countRowsOfScreening | should return count of rows from a given Screening |
| getRowTypeIndex | should return index of the rowtype for a given row |
| createEmptyHallSeatArray | should return an 2D boolean array filled with false |
| markSeatAsOccupied | should mark fields in a 2D array based on cords from Ticket |
| checkIfSeatIsValidInScreening | should eval if a given number pair is in a specified range of a screening hall |