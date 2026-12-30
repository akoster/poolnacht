# Poolnacht

Poolnacht is een strategiespel voor twee kanten op een bord van 5 bij 5 kruispunten. Het spel is een zelfstandige HTML-pagina met ingebouwde CSS en JavaScript; er zijn geen externe dependencies of buildstappen.

## Spelen

Open `index.html` in een moderne webbrowser. Je speelt met zwart tegen de AI met wit. Klik op een zwart stuk en daarna op een groen gemarkeerd kruispunt. Gebruik **Nieuw spel** om opnieuw te beginnen.

Met **Voorbeeldspel** spelen beide kanten automatisch tegen elkaar. Zwarte en witte stukken schuiven tijdens het voorbeeldspel naar hun nieuwe positie.

## Beginopstelling

- **Zwart:** twee reizigers op B1 en D1.
- **Wit:** acht ijsberen op A5–E5 en B4–D4.
- Alle naburige kruispunten zijn horizontaal, verticaal en diagonaal verbonden.

## Regels

- Spelers doen om de beurt één zet.
- Reizigers bewegen één stap langs een lijn naar een leeg kruispunt. Ze mogen ook over een aangrenzende ijsbeer naar een leeg kruispunt erachter springen; de overgesprongen ijsbeer wordt geslagen en verwijderd.
- IJsberen bewegen één stap zijwaarts of diagonaal/verticaal omlaag. Ze mogen niet omhoog.
- Een ijsbeer vangt een reiziger als de zojuist verplaatste ijsbeer die reiziger samen met een andere ijsbeer horizontaal, verticaal of diagonaal flankeert.
- **Zwart wint** zodra een reiziger rij 5 bereikt of de ijsberen geen geldige zet meer hebben.
- **Wit wint** als beide reizigers gevangen zijn of geen van beide nog een geldige zet kan doen.

De AI verdiept de zoekboom stapsgewijs en zoekt per zet maximaal 1,5 seconde; er is geen extra kunstmatige wachttijd. In de voorbeeldspelmodus gebruiken beide kanten dezelfde AI.
