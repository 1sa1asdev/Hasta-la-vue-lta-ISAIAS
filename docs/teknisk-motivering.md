# Teknisk motivering: Kvalitet (jobbet quality)

## Beslut
Ett typfel, ett lintfel eller fel formatering får stoppa en merge till main, även när appen bygger och alla tester är gröna.

## Vad den stoppar och vad den släpper igenom
Jobbet kör typkontroll (codegen och vue-tsc för klienten, tsc för API:t), eslint, prettier --check och Vitest. Branch protection kräver Kvalitet, och Image och båda deploy-jobben väntar på det. I körningen nedan stoppade typkontrollen en PR med felet `Type 'string' is not assignable to type 'number'`.

Röd körning: https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/actions/runs/37515038305

Det jobbet inte ser: API:t, nästan. Lint, formatkontroll och tester körs bara i client-workspacen, så API-koden typkontrolleras men lintas inte och formatkontrolleras inte. API:ts tester körs först i Integration. Jobbet ser inte heller fel som bara syns mot riktiga databaser.

## Alternativet vi valde bort
En pre-commit-hook (husky med lint-staged) som kör lint och format lokalt, så att bara typkontroll och tester körs i CI. Vi valde bort det för att en hook kan hoppas över med `--no-verify` och inte körs alls hos den som inte har installerat den. CI är det enda stället där vi vet att allt har körts.

## Priset
Tiden är inte priset: Kvalitet tog 47 s på main 2026-11-08, och lint och format tar ungefär en sekund var. Priset är att en PR kan bli röd för formatering som inte påverkar funktionen, och att någon måste hålla `eslint.config.js` och `tsconfig.json` (med `strict: true`) i takt med uppgraderingar av Vue och TypeScript. Typkontrollen kör codegen först, så en ändring i GraphQL-schemat kan göra Kvalitet rött utan att klientkoden ändrats.

## Vad som hade fått mig att byta
Om vi börjar stänga av regler eller lägga in `// @ts-ignore` bara för att få grönt, har reglerna slutat hjälpa oss. Då skulle jag skära ner till färre regler som vi faktiskt står för. Om vi hittar buggar i API:t som lint hade fångat, skulle jag utöka lint till api-workspacen.

## Dokumentationen jag läste
Sidan: https://eslint.org/docs/latest/use/command-line-interface (avsnittet om exit codes)
Läst: 2026-12-11
Det som avgjorde: eslint avslutar med kod 1 när det finns fel och kod 0 när det bara finns varningar, om man inte sätter `--max-warnings`. Vi kör `eslint .` utan den flaggan, så fel gör jobbet rött och varningar släpps igenom.
Det den inte svarade på: vilka regler som är värda att stoppa en merge för. Vi använder de rekommenderade uppsättningarna för JS, Vue och TypeScript, och om de är rätt nivå för oss är vårt eget beslut.

## Underskrift
Isaias Gabremichael Gabremariam, 2026-12-11

Jag har skrivit det här själv och kan försvara det muntligt.
