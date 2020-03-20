# Week 3

## Sitemap
Hier een gemakkelijke uitwerking van de sitemap. In het proof of concept wil ik registreren, inloggen een activiteit zoeken en vervolgens aanmelden voor een activiteit. Daar zijn onderstaande pagina's voor nodig. De About is een toevoeging om de rendering van static files in NodeJS aan te tonen.
![Sitemap](https://github.com/jelub2/backend2020/blob/master/project_tech/Sitemap.png?raw=true)

## Simple Use Flow
In de app wil ik bedrijven de mogelijkheid bieden om dates aan te bieden op het platform. In dit geval kunnen twee personen zich inschrijven voor de activiteit, chatten en vervolgens offline afspreken. Ook moet het mogelijk zijn om zelf activiteiten toe te voegen, denk b.v. aan picknicks. Daar komt meestal geen bedrijf aan te pas. Een ander kan zich inschrijven op jouw activiteit, wanneer jij akkoord gaat met jouw toekomstige wederhelft, kun je chatten en vervolgens offline de activiteit gaan doen.
![Use flow infograph](https://github.com/jelub2/backend2020/blob/master/project_tech/User%20flow.png?raw=true)

## Database structure
In onderstaand diagram staat de gewenste structuur van de MongoDB database. Op basis hiervan kan gemakkelijk met Mongoose een model worden gemaakt die vervolgens de afhandeling van inputdata richting de database regelt. Het voordeel van MongoDB en met name NoSQL is dat het gebruik maakt van objecten zonder structuur in tegenstelling tot SQL. Dit is ook meteen de valkuil van NoSQL, het is namelijk mogelijk om objecten aan te maken die uiteindelijk onbruikbaar worden of zelfs onvindbaar.
![DB structure](https://github.com/jelub2/backend2020/blob/master/project_tech/Database%20structure.png?raw=true)