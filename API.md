# API Documentatie

## Gebruikers

### HTTP Requests

> [!NOTE]
> Useful information that users should know, even when skimming content.

1.1 **GET** /api/gebruikers

Geeft een JSON lijst met alle gebruikers terug.

- Parameters

   - `is_lesgever=<bool>: Filtert gebruikers op lesgevers of studenten`


2.1 **GET** /api/gebruikers/<int:id>

Geeft de gebruiker terug met gegeven user_id in JSON-formaat.


2.2 **PUT** /api/gebruikers/<int:id>

Past de gebruiker met het opgegeven ID aan.


### JSON-voorstelling:
```
{
    "user": <int>,
    "is_lesgever": <bool>
}
```

## Vakken
GET /api/vakken

Geeft een lijst met alle vakken terug.
POST /api/vakken

Maakt een nieuw vak aan in de databank.
GET /api/vakken/int:id

Geeft de informatie in JSON-formaat over het vak met het opgegeven ID.
PUT /api/vakken/int:id

Past het vak met het opgegeven ID aan.
Projecten
GET /api/projecten

Geeft een lijst met alle projecten terug.
Parameters

    vak=<vak_id>: Filtert projecten op vak.

POST /api/projecten

Maakt een nieuw project aan in de databank.
GET /api/projecten/int:id

Geeft de informatie in JSON-formaat over het project met het opgegeven ID.
PUT /api/projecten/int:id

Past het project met het opgegeven ID aan.
Indieningen
GET /api/indieningen

Geeft een lijst met alle indieningen terug.
POST /api/indieningen

Maakt een nieuwe indiening aan in de databank.
GET /api/indieningen/int:id

Geeft de informatie in JSON-formaat over de indiening met het opgegeven ID.
PUT /api/indieningen/int:id

Past de indiening met het opgegeven ID aan.
Scores
GET /api/scores

Geeft een lijst met alle scores terug.
POST /api/scores

Maakt een nieuwe score aan in de databank.
GET /api/scores/int:id

Geeft de informatie in JSON-formaat over de score met het opgegeven ID.
PUT /api/scores/int:id

Past de score met het opgegeven ID aan.
Groepen
GET /api/groepen

Geeft een lijst met alle groepen terug.
Parameters

    project=<project_id>: Filtert groepen op project.
    student=<id>: Filtert groepen op student.

POST /api/groepen

Maakt een nieuwe groep aan in de databank.
GET /api/groepen/int:id

Geeft de informatie in JSON-formaat over de groep met het opgegeven ID.
PUT /api/groepen/int:id

Past de groep met het opgegeven ID aan.
Conclusie

Dit is een overzicht van de beschikbare endpoints in onze API. Door deze endpoints te gebruiken, kun je verschillende acties uitvoeren om gegevens te beheren en te manipuleren binnen onze applicatie. Als je verdere vragen hebt of hulp nodig hebt, aarzel dan niet om contact met ons op te nemen.