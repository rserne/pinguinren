# Pinguïnren

Een winters renspelletje voor één speler. Een pinguïn met kerstmuts rent over het ijs, en jij helpt hem zo ver mogelijk te komen.

- Spring over dennenbomen, sneeuwpoppen en wakken
- Glijd onder grote zwevende sneeuwballen door, die zijn te hoog om overheen te springen
- Duik onder sneeuwuilen door
- Elke meter levert 1 punt op en elk cadeautje 10
- Het tempo loopt langzaam op en om de 250 meter is er vuurwerk
- Installeerbaar als app en speelbaar zonder internet

## Besturing

| | Telefoon | Computer |
|---|---|---|
| Springen | Tik op het scherm, houd vast voor een hogere sprong | Spatiebalk of pijl omhoog |
| Glijden | Houd de knop Glijden vast | Pijl omlaag |
| Pauze | Knop rechtsboven | P of Escape |

## Op je iPhone zetten

Open de pagina in Safari, tik op Deel en kies Zet op beginscherm.

## Techniek

Alles staat in `index.html`, zonder bibliotheken en zonder bouwstap. Het script tekent alle figuren zelf op een canvas. De snelheid, de spronghoogte en de zwaartekracht staan bovenaan het blok `spel`, en de kans op elke hindernis staat in `spawn`. `sw.js` zorgt voor offline spelen. Het record en de geluidsinstelling staan in de browser van de speler (`localStorage`).

## Een nieuwe versie uitbrengen

Hoog het versienummer op in `sw.js` en in `<meta name="versie">` in `index.html`. Beide nummers moeten gelijk zijn. De app op de telefoon ziet de update bij het openen en toont een knop om bij te werken. Het record blijft staan.

## Lokaal draaien

Lokaal draaien kan met `python3 -m http.server`.

Het lettertype Fredoka valt onder de SIL Open Font License, zie de map `fonts`.
