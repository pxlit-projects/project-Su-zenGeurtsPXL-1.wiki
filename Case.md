# The case 
> Content management & publishing system news articles/blog posts
In this project, students build a full-stack application for managing and publishing internal news articles within an organization. This system enables editors to write, approve, and publish articles, keeping employees up-to-date with the latest news. The application consists of three microservices: PostService, ReviewService, and CommentService.

### Bounded context
1. Post Service: Laat redacteurs toe om posts aan te maken en aan te passen.
2. Review Service: Laat redacteurs toe om posts goed te keuren of af te wijzen
3. Comment Service: Laat gebruikers toe om reacties te plaatsen op posts
4. 

# User stories
### Post Service
- US1: Als redacteur wil ik nieuwe posts kunnen aanmaken, zodat ik nieuws en updates kan delen met de organisatie.

- US2: Als redacteur wil ik posts kunnen opslaan als concept, zodat ik er later aan kan verderwerken of kan wachten op goedkeuring

- US3: Als redacteur wil ik de inhoud van een post kunnen bewerken, zodat ik fouten kan corrigeren en inhoud kan bijwerken.

- US4: Als gebruiker wil ik een overzicht van gepubliceerde posts kunnen zien, zodat ik op de hoogte blijf van het laatste nieuws.

- US5: Als gebruiker wil ik posts kunnen filteren op basis van inhoud, auteur & categorie

### Review Service
- US7: Als hoofdredacteur wil ik ingediende posts kunnen bekijken en goedkeuren of afwijzen, zodat alleen goedgekeurde content wordt gepubliceerd. 

- US8: Als redacteur wil ik een melding ontvangen wanneer een post goedgekeurd of afgewezen is, zodat ik weet of het gepubliceerd kan worden of moet worden herzien.

- US9: Als redacteur wil ik opmerkingen kunnen toevoegen bij afwijzing van een post, zodat de redacteur weet welke wijzigingen er nodig zijn.

### Comment Service
- US10: Als gebruiker wil ik een reactie kunnen plaatsen op een post, zodat ik mijn mening kan delen of vragen kan stellen
 
- US11:  Als gebruiker wil ik reacties van andere collega’s kunnen lezen, zodat ik een indruk krijg van hun mening of vragen over het artikel

- US12: Als gebruiker wil ik mijn eigen reacties kunnen bewerken of verwijderen, zodat ik altijd mijn eigen bijdragen kan corrigeren of verwijderen

# Authentication
Uitwerken van authenticatiesysteem is niet nodig

### Frontend
AuthService die de rol / user bijhoudt.
Wijzigen rol / user via login scherm, geen communicatie met backend nodig

### Backend
Leest rol / user uit de header en gebruikt deze in de logica

# Extra
Er moet communicatie zijn tussen je microservices
1. met Open-Feign
2. via de message bus
Microservices moeten onafhankelijk van elkaar blijven werken
Test coverage moet 70% (backend) & 50% (frontend) zijn
Pas LogBack toe in elke microservice, log zeker naar file.
Kortom, alles gezien in de labos, dient toegepast te worden in je case.


