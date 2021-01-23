In diesem Dokument werden die einzelnen (internen) Errors erläutert.

## Table of contents
[Error-Throwing](#Error-Throwing)
[Error-Verzeichnis](#Error-Verzeichnis)
* 

## Error-Throwing
Wenn ein Error auftritt wird dieser analog zum nachstehenden Schema zurückgegeben. Im Frontend kann folglich immer getestet werden ob data.error existiert und den Error anschließend behandeln.
```
{
     data: {
          error: {
               message: "xx"
          }
     }
}
```

## Error-Verzeichnis
### This movie does not exist!
### No movie was passed to the function!
### 
### 
### 