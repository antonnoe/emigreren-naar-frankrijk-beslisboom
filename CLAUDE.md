# CLAUDE.md

## eerst kijken of een andere sessie bezig is

Vóór elk werk in deze repo (bouwen, keuren, pushen), ook als de vraag alleen "status" is:

1. `git fetch origin`, dan `git log origin/main --since=24.hours --format='%h %ci %s %(trailers:key=Claude-Session,valueonly)'` en `git ls-remote --heads origin` voor open takken.
2. Staan er commits of open takken van een andere sessie (een andere Claude-Session-link dan de jouwe), doe dan niets en meld Anton eerst welke sessie het werk leidt, met de link. Merge-commits van Anton en geautomatiseerde commits (cron, bots) tellen niet mee.
3. Een vraag of "status" is geen opdracht om te bouwen.

Aanleiding: op 9-12-2026 bouwden twee chats tegelijk aan recht-infofrankrijk en maakten elkaars werk kapot. Deze regel geldt voor elke sessie, in of buiten een claude.ai-project.


Repo: emigreren-naar-frankrijk-beslisboom

## Wat dit is
Beslisboom en scenariocheck voor wie naar Frankrijk wil emigreren, met aanbevolen acties en tools en een dossier als pdf (bron: index.html, titel "Emigreren naar Frankrijk, Scenario Check", en de versie 0.8 in wizard.js en script.js).

## Live adres
Niet in de repo vastgelegd.

## Opbouw
- `index.html`: de werkende pagina, met de vragen (`vragen`) en de logica inline in een `<script>`-blok.
- `wizard.js`, `script.js`, `pdf.js`: losse modules (routing-engine, scoring-engine, pdf-export). `index.html` laadt ze niet; `pdf.js` is nog een plaatshouder die alleen een melding in de pdf zet.
- `tree-config.json`: vragenlijst voor de wizard (door `wizard.js` geladen).
- `missing-tools.json`: lijst met nog ontbrekende modules en hun status.
- `pdf-template.md`: sjabloon voor het emigratiedossier met velden als `{{Leeftijd}}`.

## Techniek
Statische pagina zonder buildstap. Antwoorden worden in de LocalStorage van de browser bewaard (sleutel `migrationState` in `wizard.js`). `pdf.js` importeert jsPDF, maar er is geen package.json.

## Externe diensten en namen van omgevingsvariabelen
- Verwijzingen naar tools op infofrankrijk.com (financieel kompas, onderwijs, taal), service-public.fr en ameli.fr.
- Geen sleutels en geen omgevingsvariabelen.

## Hoe het live gaat
Niet in de repo vastgelegd: geen workflow, geen configuratie voor Pages, Vercel of Netlify.

## Regels en besluiten
Alleen wat in pdf-template.md staat: het dossier heeft zeven delen (persoonlijk profiel, wonen en pand, werk en ondernemerschap, onderwijs en logistiek kinderen, zorg en verzekering, integratie en plan B, wat te doen bij onzekerheden) en noemt als bronankers INSEE, INED, Service-Public, Belastingdienst, URSSAF en CPAM.
Verder: nog geen vastgelegd.

## Laatst nagelopen
Laatst nagelopen: 5 november 2026
