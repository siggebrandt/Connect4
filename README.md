# Connect Four

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

**Ett webbaserat tvåspelarsspel i Fyr i rad**

[Spela på GitHub Pages](https://siggebrandt.github.io/Connect4)

## Förhandsvisning

Spelet visas på en responsiv startskärm. Från startskärmen kan spelare börja en omgång, återställa poängen eller öppna projektets GitHub-sida.

När spelet börjar visas ett 7 × 6-bräde med två spelarnas poäng i översta navigeringsfältet.

## Om projektet

Connect Four är ett klassiskt strategispel för två spelare. Projektet är byggt med ren HTML, CSS och JavaScript utan ramverk eller externa JavaScript-bibliotek.

Spelet låter spelarna turas om att placera brickor i ett 7 × 6-bräde. Den första spelaren som får fyra brickor i rad horisontellt, vertikalt eller diagonalt vinner omgången.

> Projekt (VG), Digital Design och Utveckling 2, Malmö Universitet, höstterminen 2024.

## Funktioner

- Två spelare turas om på samma enhet
- Automatisk placering i den lägsta lediga raden i vald kolumn
- Vinstdetektering i alla fyra riktningar
- Poängräkning för Player 1 och Player 2
- Oavgjort när hela brädet är fyllt
- Möjlighet att starta om spelet eller återställa poängen
- Responsiv spelplan för mindre skärmar
- Anpassad startskärm med länkar och spelkontroller

## Teknisk översikt

```mermaid
flowchart LR
    A[Användaren] --> B[index.html]
    B --> C[CSS / Responsiv layout]
    B --> D[script.js]
    D --> E[Startskärm]
    D --> F[Spelbräde]
    F --> G{Kontrollera drag}
    G -->|Fyra i rad| H[Uppdatera poäng]
    G -->|Fullt bräde| I[Oavgjort]
    G -->|Inga fyra i rad och lediga rutor| J[Byt spelare]
```

## Spelregler

1. Spelaren väljer en kolumn genom att klicka på en ruta i den kolumnen.
2. Brickan placeras i den lägsta lediga rutan.
3. Spelarna byter tur automatiskt efter varje giltigt drag.
4. Fyra sammanhängande brickor horisontellt, vertikalt eller diagonalt ger en vinst.
5. Om brädet fylls utan vinnare registreras spelet som oavgjort.

## Projektstruktur

```text
Connect4/
├── index.html
├── script.js
├── css/
│   ├── style.css
│   └── res.css
├── assets/
│   ├── close.png
│   ├── restart.png
│   └── shanti.ttf
└── README.md
```

## Kör projektet lokalt

Ingen installation eller build-process krävs.

Öppna `index.html` i en modern webbläsare.

## Resurser

- Anpassad font: `assets/shanti.ttf`
- Ikoner: `assets/close.png` och `assets/restart.png`

## Implementationsdetaljer

- Spelbrädet består av 6 rader och 7 kolumner.
- Varje ruta representeras av ett DOM-element med `row`- och `col`-data.
- Klick hanteras i `script.js`, som placerar brickan i den lägsta lediga rutan.
- Vinster kontrolleras i fyra riktningar: horisontell, vertikal och de två diagonalerna.
- Poängen lagras i JavaScript och gäller under den aktuella sidladdningen. Poängen återställs vid en uppdatering av sidan eller via knappen för att nollställa poängen.
- Ett startskärmsläge används innan spelet startas och om användaren avslutar en pågående omgång.

---

Utvecklat som ett utbildningsprojekt vid Malmö Universitet.
