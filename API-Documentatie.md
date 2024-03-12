# Gebruikers

## HTTP Requests

### 1. /api/gebruikers

   - **GET**: Krijg een lijst van alle gebruikers in JSON-formaat.
      - Parameters:
         - `is_lesgever=<bool>`: Filtert gebruikers op lesgevers of studenten

### 2. /api/gebruikers/\<int:id\>

   - **GET**: Krijg de gebruiker met gegeven `user_id` in JSON-formaat.
   - **PUT**: Pas de gebruiker met gegeven `user_id` aan. Zie `JSON-voorstelling` voor `body` vereisten.

## JSON-voorstelling:
```py
{
    "user": <int>,
    "is_lesgever": <bool>
}
```


# Vakken

## HTTP Requests

### 1. /api/vakken
   - **GET**: Krijg een lijst van alle vakken in JSON-formaat.
   - **POST**: Maak een nieuw vak aan. Zie `JSON-voorstelling` voor `body` vereisten.

### 2. api/vakken/\<int:id\>
   - **GET**: Krijg het vak met gegeven `vak_id` in JSON-formaat.
   - **PUT**: Pas het vak met gegeven `vak_id` aan. Zie `JSON-voorstelling` voor `body` vereisten.
   - **DELETE**: Verwijder het vak met gegeven `vak_id`

## JSON-voorstelling:
```py
{
    ("vak_id": <int>),
    "naam": <string>,
    "studenten": <list[int]>,
    "lesgevers": <list[int]>
}
```

## Validatie Testen

   - Een gebruiker in `studenten` moet voldoen aan `is_lesgever=false`.
   - Een gebruiker in `lesgevers` moet voldoen aan `is_lesgever=true`.


# Projecten

## HTTP Requests

### 1. /api/projecten
   - **GET**: Krijg een lijst van alle projecten in JSON-formaat.
      - Parameters:
         - `vak=<int>`: Filtert projecten op hun corresponderend vak.
   - **POST**: Maak een nieuw project aan. Zie `JSON-voorstelling` voor `body` vereisten.

### 2. api/projecten/\<int:id\>
   - **GET**: Krijg het project met gegeven `project_id` in JSON-formaat.
   - **PUT**: Pas het project met gegeven `project_id` aan. Zie `JSON-voorstelling` voor `body` vereisten.
   - **DELETE**: Verwijder het project met gegeven `project_id`


## JSON-voorstelling:
```py
{
    ("project_id": <int>),
    "titel": <string>,
    "beschrijving": <string>,
    "opgave_bestand": <file>,
    "vak": <int>,
    ["max_score": <int>, default=20],
    ["deadline": <YYYY-MM-DDTHH:MM>]
}
```

## Validatie Testen
   - `deadline` moet na de huidige datum liggen.



# Groepen

## HTTP Requests

### 1. /api/groepen
   - **GET**: Krijg een lijst van alle groepen in JSON-formaat.
      - Parameters:
         - `groep=<int>`: Filtert groepen op hun corresponderende groep.
         - `student=<int>`: Filter groepen op hun bijhorende studenten. 
   - **POST**: Maak een nieuwe groep aan. Zie `JSON-voorstelling` voor `body` vereisten.

### 2. api/groepen/\<int:id\>
   - **GET**: Krijg de groep met gegeven `groep_id` in JSON-formaat.
   - **PUT**: Pas de groep met gegeven `groep_id` aan. Zie `JSON-voorstelling` voor `body` vereisten.
   - **DELETE**: Verwijder de groep met gegeven `groep_id`


## JSON-voorstelling:
```py
{
    ("groep_id": <int>),
    "studenten": <list[int]>,
    "project": <int>
}
```

## Validatie Testen
   - Alle gebruikers in de lijst `studenten` moeten voldoen aan `is_lesgever=false`
   - Voor een gegeven project mag een student in maximum één groep zitten.


# Indieningen

## HTTP Requests

### 1. /api/indieningen
   - **GET**: Krijg een lijst van alle indieningen in JSON-formaat.
      - Parameters:
         - `groep=<int>`: Filtert indieningen op hun corresponderende groep.
   - **POST**: Maak een nieuwe indiening aan. Zie `JSON-voorstelling` voor `body` vereisten.

### 2. api/indieningen/\<int:id\>
   - **GET**: Krijg de indiening met gegeven `indiening_id` in JSON-formaat.
   - **DELETE**: Verwijder de indiening met gegeven `indiening_id`

### 3. api/indiening_bestanden
   - **GET**: Krijg een lijst van alle indiening bestanden in JSON-formaat.
      - Parameters:
         - `indiening=<int>`: Fitlert indiening bestanden op hun corresponderende indiening.

### 4. api/indiening_bestanden/\<int:id\>
   - **GET**: Krijg het indiening bestand met gegeven `indiening_bestand_id` in JSON-formaat.

## JSON-voorstelling:
```py
# Indiening 
{
   ("indiening_id": <int>),
   "groep": <int>,
   "indiening_bestanden": <list[file]>,
   ("tijdstip": <YYYY-MM-DDTHH:MM>)
}

# Indiening Bestand
{
   ("indiening_bestand_id": <int>),
   "indiening": <int>,
   "bestand": <file>
}
```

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