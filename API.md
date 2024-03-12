API Documentatie

Welkom bij de documentatie van onze API. Hier vind je alle informatie die je nodig hebt om met onze API te werken.
Inleiding

Onze API biedt endpoints voor het beheren van gebruikers, vakken, projecten, indieningen, scores en groepen. Deze endpoints kunnen worden gebruikt om gegevens op te halen, toe te voegen, bij te werken en te verwijderen.
Gebruikers
GET /api/gebruikers

Geeft een lijst met alle gebruikers terug.
Parameters

    is_lesgever=<bool>: Als dit true is, zal de lijst enkel lesgevers bevatten. Als dit false is, zal de lijst enkel studenten bevatten.
    heeft_vak=<vak_id>: Geeft enkel gebruikers terug die het vak met het opgegeven ID volgen/geven.

POST /api/gebruikers

Maakt een nieuwe gebruiker aan in de databank.
GET /api/gebruikers/int:id

Geeft de informatie in JSON-formaat over de gebruiker met het opgegeven ID.
PUT /api/gebruikers/int:id

Past de gebruiker met het opgegeven ID aan.
Vakken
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