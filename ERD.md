![ERD-Diagramm der Firestore Datenbank](https://drive.google.com/uc?export=view&id=1GzBXPSouR7G98spL23zAE7bkLgVeX-w3)


## JSON
```javascript
{
    "live": {
        "events": {
            "movies": {
                "${movie_id}": {
                    "description": String,
                    "category": String,
                    "duration": number,
                    "name": String,
                    "priority": number
                }
            },
            "screenings": {
                "${screening_id}": {
                    "hall": ${hall_id},
                    "movie": ${movie_id},
                    "price": number,
                    "startTime": number
                }
            },
            "tickets": {
                "${ticket_id}": {
                    "buyTime": number,
                    "row": number,
                    "screening": ${screening_id},
                    "seat": number,
                    "user": ${user_id}
                }
            }
        },
        "infrastructure": {
            "halls": {
                "${hall_id}": {
                    "name": String,
                    "rows": [
                        {
                             "count": number,
                             "type": ${rowtype_id}
                        }
                    ],
                    "width": number
                }
            },
            "rowtypes": {
                "${rowtype_id}": {
                    "name": String,
                    "price": number
                }
            }
        },
        "users" : {
            "customers": {
                "${customer_id}" : {
                #####
                }
            }
        },
        "sync": {
            "screenings": {
                "${screening_id}" : {
                #####
                }
        }
    }
}
```