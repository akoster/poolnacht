# Poolnacht

Poolnacht is een strategiespel voor twee kanten op een bord van 5 bij 5 kruispunten. Het spel is een zelfstandige HTML-pagina met ingebouwde CSS en JavaScript; er zijn geen externe dependencies of buildstappen.

## Spelen

Open `index.html` in een moderne webbrowser. Je speelt met zwart tegen de AI met wit. Klik op een zwart stuk en daarna op een groen gemarkeerd kruispunt. Gebruik **Nieuw spel** om opnieuw te beginnen.

Gebruik de vlagknop bovenaan om tussen Nederlands en Engels te wisselen. Met `?analysis=true` achter de URL worden de analysehulpmiddelen getoond: **Voorbeeldspel**, partij naspelen, de AI-zoekdiepte en het paneel **Partijzetten**.

Plak of typ een reeks zetten in het invoerveld bovenaan en kies **Naspelen**. De zetten in het paneel **Partijzetten** zijn in volgorde kopieerbaar; tijdens het afspelen kun je pauzeren, teruggaan en vooruitgaan.

## Beginopstelling

- **Zwart:** twee reizigers op B1 en D1.
- **Wit:** vijf ijsberen op A5, B5, D5, E5 en C4.
- Alle naburige kruispunten zijn horizontaal, verticaal en diagonaal verbonden.

## Regels

- Spelers doen om de beurt één zet.
- Reizigers bewegen één stap langs een lijn naar een leeg kruispunt. Ze mogen ook over een aangrenzende ijsbeer naar een leeg kruispunt erachter springen; de ijsbeer blijft daarbij op het bord.
- IJsberen bewegen één stap zijwaarts of diagonaal/verticaal omlaag. Ze mogen niet omhoog.
- Een ijsbeer vangt een reiziger als de zojuist verplaatste ijsbeer die reiziger samen met een andere ijsbeer horizontaal of verticaal flankeert. Diagonale insluiting telt niet. Zodra één reiziger gevangen is, wint wit direct.
- **Zwart wint** zodra een reiziger rij 5 bereikt of de ijsberen geen geldige zet meer hebben.
- **Wit wint** als één reiziger gevangen is of zwart geen geldige zetten meer kan doen.

De AI verdiept de zoekboom stapsgewijs en zoekt per zet maximaal 2,5 seconde; er is geen extra kunstmatige wachttijd. In de voorbeeldspelmodus gebruiken beide kanten dezelfde AI.
