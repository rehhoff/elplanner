# Plantegning: underfaner og nødlys

Planlagt og udført af Claude Sonnet 5.5 2026-11-30 efter ønske fra Alexander (Opus ikke brugt; planen er skrevet efter, ikke før, koden, fordi opgaven voksede under samtalen; Fable/Opus må gennemgå). Status: færdig (10.49.0). Skema 25 → 26. Opgaven er den eneste, der ændrer datamodellen nu.

## Aftaler (2026-11-30)

- Hver tegning har en type: Brugsgenstande, Brandlukninger eller Nødlys. Fanen Plantegning har en underfane pr. type. Kun den fanes tegninger vises, og kun dens komponenter kan placeres. Typen vælges ved upload (den aktive underfane) og kan rettes i sidepanelet.
- Brandlukninger kan kun placeres på Brandlukninger. Nødlys er brugsgenstande med symbolet Nødlys (`nod`, automatisk ud fra "nødlys", "nødbelysning" eller "flugtvej" i navnet), tavler og samlepunkter. Brugsgenstande har resten.
- Virtuelle kabler på Nødlys: Træk kabel. Klik på en prik, evt. på tegningen for knæk, og på næste prik. Streg i tegningen, liste med længde (med målestok) og med i dokumentationen.

## Datamodel (skema 26)

`tegninger[].type` (standard `brug`) og `tegninger[].kabler: [{ id, fra, til, via:[{ x, y }] }]` (`fra`, `til` er punktnøgler som i `punkter`). Kabler til prikker, der er fjernet, beholdes i data, men vises ikke (som prikker til slettede komponenter). Ingen ny billedliste.

## Filer

`js/data.js` (`norm()`, `SCHEMA`), `js/plan.js`, `js/app.js` (tilstand, symbolet), `js/diagram.js` (symbolet og tegnet), `index.html`, `css/app.css`, `tests/smoke.py` (opgradering fra skema 25, type, kabel).

## Ikke med nu

- Kabeltype, tværsnit eller gruppe på de virtuelle kabler. Længden føres ikke automatisk ind på brugsgenstanden.
- Kabler på de andre typer.

## Ændring 2026-11-30 (skema 27, 10.50.0)

Alexander ønskede at kunne krydse af, hvilke underfaner en tegning ligger på, så den ikke skal uploades igen. `type` blev til `typer` (liste, mindst én; `type` flyttes ved opgradering). Prikker og kabler hører til tegningen og deles; hver underfane viser kun de prikker, der hører til den (`planHoerer`: brandlukninger kun på Brandlukninger, nødlys-brugsgenstande kun på Nødlys, dataudtag kun på Brugsgenstande, tavler og samlepunkter på Brugsgenstande og Nødlys). Kabler vises kun på Nødlys. Dokumentationen har tegningen én gang pr. underfane med den fanes prikker.
