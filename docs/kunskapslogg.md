# Kunskapslogg – Isaias

Teamrepo: [MariaMagdalenaRios/Hasta-la-vue-lta](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta). Varje vecka är arbetet mellan två taggar: vecka 38 är allt fram till `M0`, vecka 39 är `M0`–`M1`, vecka 40 är `M1`–`M2` och så vidare till vecka 50, som är `M11`–`M12`. Under varje vecka pekar jag bara på det jag gjorde mellan just de taggarna. PR-länkarna går till teamrepot.

## Sammanfattning

### Del 1 – Cloud, CI/CD och arbetsmetodik

| Kursmål | Post i vecka | Var det syns i mitt arbete | Siktar på VG |
| --- | --- | --- | --- |
| Cloud 1 – hostinglösningar | 44 (`M5`–`M6`) | Granskning av [PR #112](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/112) | – |
| Cloud 2 – serverless | 45 (`M6`–`M7`) | [PR #148](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/148), [`docs/pipeline.md`](pipeline.md) avsnittet Deploy → Azure Functions | – |
| Cloud 3 – CI | 39 (`M0`–`M1`) | [Issue #14](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/issues/14) (ruleset på main), granskning av [PR #12](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/12) | – |
| Cloud 4 – containrar (Docker) | 41 (`M2`–`M3`) | [Issue #51](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/issues/51), [Issue #55](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/issues/55), granskning av [PR #67](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/67) | – |
| Cloud 5 – kvalitetssäkring | 40 (`M1`–`M2`) | [PR #45](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/45), [`.github/workflows/ci.yml`](../.github/workflows/ci.yml) (steget Typecheck) | – |
| Cloud 6 – kvalitetssäkring (tester) | 40 (`M1`–`M2`) | [PR #41](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/41), [PR #48](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/48) | – |

Cloud 12–13 (VG) prövas i min [tekniska motivering](https://github.com/1sa1asdev/Hasta-la-vue-lta-ISAIAS/blob/teknisk-motivering/docs/teknisk-motivering.md) och på VG-passet, inte i loggen.

### Del 2 – Avancerad fullstackutveckling

| Kursmål | Post i vecka | Var det syns i mitt arbete | Siktar på VG |
| --- | --- | --- | --- |
| Fullstack 1 – NoSQL | 41 (`M2`–`M3`) | Granskning av [PR #64](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/64), merge av [PR #65](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/65) ([`databas.md`](decisions/databas.md)), [Issue #55](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/issues/55) | – |
| Fullstack 2 – GraphQL | 42 (`M3`–`M4`) | [PR #82](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/82), [PR #83](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/83), granskning av [PR #79](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/79) | – |
| Fullstack 3 – TypeScript | 40 (`M1`–`M2`) | [PR #45](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/45), [PR #41](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/41), granskning av [PR #42](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/42) | – |
| Fullstack 4 – ramverket | 38 (fram till `M0`) | Granskning av [PR #8](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/8) ([`docs/debt.md`](debt.md)), [`Rules/`](../Rules/) | – |
| Fullstack 5 – routing och state | 39 (`M0`–`M1`) | Ingen egen PR mellan `M0` och `M1` | – |
| Fullstack 6 – rendering | 48 (`M9`–`M10`) | Ingen egen PR mellan `M9` och `M10` | – |
| Fullstack 7 – prestanda och struktur | 48 (`M9`–`M10`) | Ingen egen PR mellan `M9` och `M10` | – |
| Fullstack 8 – OWASP | 46 (`M7`–`M8`) | [PR #151](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/151), [`docs/security.md`](security.md), [`api/src/lib/password.js`](../api/src/lib/password.js) | – |
| Fullstack 9 – headless CMS | 47 (`M8`–`M9`) | Egen uppsättning av Contentful (inte committad) | – |
| Fullstack 19 – argumentera för val av API, databas och säkerhet | 49 (byggs upp i 41, 42, 46) | [`databas.md`](decisions/databas.md) och [PR #65](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/65) (v. 41), [PR #82](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/82) (v. 42), [PR #151](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/151) (v. 46) | Ja |

---

## Vecka 38 – Ramverket och arbetssättet
**Kursmål:** Fullstack 4 (ramverket) · arbete fram till taggen `M0`

### Vad jag förstått
Fullstack 4: Vue bygger sidan av komponenter som var och en har sin egen state och sin egen mall. När en `ref` ändras ritar Vue om bara det som beror på den, så man behöver aldrig röra DOM:en själv. Innan trodde jag att en vy var en sida. Nu ser jag den mer som en funktion av data: samma vy ska se rätt ut när datan laddar, när den är tom och när API:et svarar med fel. När vi gick igenom den ärvda koden såg jag hur mycket som blir fel när det mönstret saknas, till exempel vyer utan loading- och error-hantering.

Arbetssättet: jag skrev branchstrategin och våra working agreements i början. Vi valde ett Gitflow-liknande flöde med `main` och `development`, och att varje PR måste godkännas av minst en person innan merge.

### Var det syns i mitt arbete
Fullstack 4: jag granskade och godkände skuldlistan i [PR #8](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/8), [`docs/debt.md`](debt.md), där vi gick igenom den ärvda klientkoden. Ingen egen Vue-kod den här veckan.
Arbetssättet: [`Rules/Branchstrategi.md`](../Rules/Branchstrategi.md) och [`Rules/Working agreements.md`](../Rules/Working%20agreements.md), avsnittet PR REQUIREMENTS.

### Kvar att förstå
När man ska bryta ut en komponent och när det bara gör koden svårare att följa.

### Siktar på VG
Nej.

## Vecka 39 – Routing, state och CI
**Kursmål:** Fullstack 5 (routing och state) · Cloud 3 (CI) · arbete mellan `M0` och `M1`

### Vad jag förstått
Fullstack 5: routern väljer vilken vy som visas utifrån adressen, utan att sidan laddas om. State som flera vyer behöver, till exempel vem som är inloggad, lägger man i en Pinia-store i stället för att skicka den mellan komponenter med props. En sak man måste tänka på är att en adress som användaren kan styra, till exempel vart man skickas efter inloggning, inte får leda till en annan sajt (open redirect).

Cloud 3: CI betyder att varje push och PR körs genom samma kontroller på GitHub, inte bara hos den som skrev koden. Det viktiga är att ett rött jobb faktiskt stoppar merge. Det gör branch protection, inte själva workflowen.

### Var det syns i mitt arbete
Fullstack 5: ingen egen PR mellan `M0` och `M1`. Jag jobbade med CI-delen den här veckan.
Cloud 3: [Issue #14](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/issues/14), rulesetet på `main` som kräver PR, minst ett godkännande, gröna status checks och att grenen är uppdaterad mot main. Jag granskade och godkände CI-workflowen i [PR #12](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/12) och PR-mallen i [PR #6](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/6).

### Kvar att förstå
När state ska ligga i en store och när det räcker med props.

### Siktar på VG
Nej.

## Vecka 40 – TypeScript och kvalitetssäkring
**Kursmål:** Fullstack 3 (TypeScript) · Cloud 5, 6 (kvalitetssäkring) · arbete mellan `M1` och `M2`

### Vad jag förstått
Fullstack 3: TypeScript hittar fel innan koden körs, men bara om någon faktiskt kör typkontrollen. Vite bygger appen även om typerna är fel. Därför behövs ett eget steg, `tsc --noEmit` för API:t och `vue-tsc` för klienten. Delade typer i `shared/` gör att klient och API är överens om hur datan ser ut.

Cloud 5 och 6: kvalitetssäkring i CI är kontroller som får stoppa en merge: typkontroll, lint, formatkontroll och tester. Ett regressionstest skriver man för en bugg man redan har hittat, så att den inte kommer tillbaka. Komponenttester kontrollerar det användaren ser, inte hur koden är skriven inuti.

### Var det syns i mitt arbete
Fullstack 3 och Cloud 5: [PR #45](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/45), typecheck för både client och api i CI. Steget heter Typecheck i jobbet Kvalitet i [`.github/workflows/ci.yml`](../.github/workflows/ci.yml). Här stoppade det ett typfel: [körning 37515038305](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/actions/runs/37515038305). Jag granskade också TypeScript-konfigurationen för API:t i [PR #42](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/42).
Cloud 6: [PR #41](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/41), rättade `elevationGain` som räknade fel när en mätpunkt saknade höjd, med regressionstest i [`client/lib/tours.test.ts`](../client/lib/tours.test.ts) (skuld 16 i [`docs/debt.md`](debt.md)). [PR #48](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/48), komponenttester med Vue Testing Library för `GuidesView`, `ToursView` och `TourDetailView` (laddning, tomt svar, API-fel, sökning).

### Kvar att förstå
Hur mycket man ska testa på komponentnivå jämfört med enhetstester av ren logik.

### Siktar på VG
Nej.

## Vecka 41 – NoSQL och containrar
**Kursmål:** Fullstack 1 (NoSQL) · Cloud 4 (Docker) · arbete mellan `M2` och `M3`

### Vad jag förstått
Fullstack 1: i MongoDB sparas data som dokument, så en tur kan ha sina mätpunkter inuti sig i stället för i en egen tabell. Det passar när man nästan alltid läser allt tillsammans. Relationer mellan användare, guider och turer passar bättre i Postgres. Jag trodde först att vi skulle flytta allt till Mongo, men det blev en läskopia av turloggarna, och Postgres är fortfarande källan.

Cloud 4: en Docker-image innehåller allt appen behöver för att köras, så den startar likadant hos alla. Compose startar flera containrar som pratar med varandra via tjänstenamn, till exempel `api` och `postgres`. Det jag lärde mig mest av var att testa från en ren klon, eftersom saker som bara finns lokalt då syns.

### Var det syns i mitt arbete
Fullstack 1: jag granskade Mongo-konfigurationen i [PR #64](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/64) och mergade dokumentmodellen för turer i [PR #65](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/65) ([`docs/decisions/databas.md`](decisions/databas.md)). [Issue #55](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/issues/55): verifierade från en ren klon att seed fyllde databaserna och att alla 40 guider visades.
Cloud 4: [Issue #51](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/issues/51), Dockerfiles och `.dockerignore`. [Issue #55](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/issues/55), `docker compose up --build` från en ren klon i `/tmp`. Jag granskade Compose-filen med fyra tjänster i [PR #67](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/67).

### Kvar att förstå
Hur man håller två databaser i takt när data tas bort i Postgres men ligger kvar i Mongo.

### Siktar på VG
Ja, Fullstack 19 (databasvalet). Sammanfattas i vecka 49.

## Vecka 42 – GraphQL
**Kursmål:** Fullstack 2 (GraphQL) · arbete mellan `M3` och `M4`

### Vad jag förstått
Fullstack 2: med GraphQL finns en enda endpoint och klienten väljer själv vilka fält den vill ha. Det minskar överflödig data, men inte automatiskt antalet databasfrågor. Om varje tur hämtar sin användare för sig blir det N+1 frågor. DataLoader samlar ihop dem till en fråga per typ.

Den här veckan byggde jag klientens image med flera steg: Node bygger appen och Nginx serverar den och skickar `/api/` och `/graphql` vidare till API:et. Då kan klienten använda relativa adresser i stället för `http://localhost:4000`.

### Var det syns i mitt arbete
Fullstack 2: [PR #82](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/82), proxy för `/graphql` i Nginx och relativ URL i klienten. [PR #83](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/83), verifierade `{ __typename }` genom proxyn från en ren klon, och att API:t inte längre nås direkt på port 4000. Jag granskade GraphQL-API:t (schema, resolvers och tester) i [PR #79](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/79).

### Kvar att förstå
Hur man begränsar hur djupa eller tunga frågor en klient får skicka.

### Siktar på VG
Ja, Fullstack 19 (API-valet). Sammanfattas i vecka 49.

## Vecka 43 – GraphQL i klienten
**Kursmål:** fri post · arbete mellan `M4` och `M5`

### Vad jag förstått
Jag ansvarade för att samla bevisen för M5. Det mest intressanta var codegen: när jag tog bort `distanceM` ur schemat på en slängbranch failade `npm run typecheck` i klienten. Schemat och klienten hänger alltså ihop genom typerna. Jag såg också att urql cachar svar, så när man går tillbaka till en vy skickas inga nya anrop, och att DataLoader tog `Tours` från 138 till 4 databasfrågor.

### Var det syns i mitt arbete
[PR #103](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/103): bevisen B1–B7 i README, [`docs/testing.md`](testing.md) och [`docs/pipeline.md`](pipeline.md) (Integration-jobbets tid, 55 s på PR och 50 s på main). Jag granskade Integration-jobbet med riktiga databaser i [PR #102](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/102).

### Kvar att förstå
När urql:s cache visar gammal data och hur man tvingar fram en ny hämtning.

### Siktar på VG
Nej.

## Vecka 44 – Hosting och moln
**Kursmål:** Cloud 1 (hostinglösningar) · arbete mellan `M5` och `M6`

### Vad jag förstått
Cloud 1: vi kör staging på Azure Container Apps, fyra containrar (client, api, postgres, mongo) i samma app. Den skalar ner till noll när ingen använder den, vilket är billigt men ger kallstart. Databaserna har ingen beständig lagring, så datan kan försvinna vid en ny revision. Det duger för staging men inte för produktion. Bara klienten är publik, och Nginx skickar API-anropen vidare internt. I molnet går det inte att ha svaga standardvärden för hemligheter, eftersom appen då är nåbar för alla.

### Var det syns i mitt arbete
Cloud 1: jag granskade och godkände [PR #112](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/112), som kräver `JWT_SECRET` och tar bort svaga standardhemligheter inför molnet. Beslutet om hosting: [`docs/decisions/hosting.md`](decisions/hosting.md) (teamets).

### Kvar att förstå
Vad det skulle kosta att flytta databaserna till en managed tjänst.

### Siktar på VG
Nej.

## Vecka 45 – Serverless
**Kursmål:** Cloud 2 (serverless) · arbete mellan `M6` och `M7`

### Vad jag förstått
Cloud 2: en serverless-funktion körs bara när den anropas och skalar själv. Man betalar per körning, inte för en server som står på. Priset är kallstart: i vår mätning tog första anropet 1 045 ms och nästa 229 ms. Vi använder Azure Functions direkt och inte Serverless Framework, eftersom resten redan ligger i Azure.

### Var det syns i mitt arbete
Cloud 2: [PR #148](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/148), jobbet `Deploy → Azure Functions` i [`.github/workflows/ci.yml`](../.github/workflows/ci.yml). Det väntar på Kvalitet, körs bara vid push till main, loggar in med OIDC utan nya secrets, maskar funktionsnyckeln i loggen och kör ett röktest med omförsök för kallstart. Dokumenterat i [`docs/pipeline.md`](pipeline.md). Jag var collaborator utan admin, så jag skrev ner i PR:en vad ägaren behövde lägga in i Azure och GitHub.

### Kvar att förstå
Hur Flex Consumption skiljer sig från vanlig Consumption i pris och kallstart.

### Siktar på VG
Nej.

## Vecka 46 – OWASP
**Kursmål:** Fullstack 8 (OWASP) · arbete mellan `M7` och `M8`

### Vad jag förstått
Fullstack 8: OWASP Top 10 är en lista över de vanligaste säkerhetshålen. Vi skrev först tester som visade hålen (9 röda) och fixade dem sedan. Min del var lösenorden (A04 och A07). Innan låg de som `plaintext:<lösenord>` i databasen. Nu hashas de med scrypt och ett eget salt per användare. Inloggningen svarar likadant och tar ungefär lika lång tid oavsett om e-posten eller lösenordet är fel, så man kan inte lista ut vilka konton som finns. Token gäller en timme och ligger i minnet i stället för i `localStorage`, där all JavaScript på sidan kan läsa den. Efter inloggning skickas man bara vidare till en relativ adress, så länken inte kan användas för open redirect.

### Var det syns i mitt arbete
Fullstack 8: [PR #151](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/151), säkerhetstesterna och läget före fixarna i [`docs/security.md`](security.md). I samma PR finns mina lösenordsfixar: scrypt, `timingSafeEqual` och 201/409 på register. Koden finns i [`api/src/lib/password.js`](../api/src/lib/password.js), [`api/src/routes/auth.js`](../api/src/routes/auth.js), [`client/src/lib/token.ts`](../client/src/lib/token.ts), [`client/src/stores/auth.ts`](../client/src/stores/auth.ts) och [`LoginView.vue`](../client/src/views/LoginView.vue).

### Kvar att förstå
Hur en refresh-token i en httpOnly-cookie skulle fungera, så att man inte loggas ut vid omladdning.

### Siktar på VG
Ja, Fullstack 19 (säkerhetsvalen). Sammanfattas i vecka 49.

## Vecka 47 – Headless CMS
**Kursmål:** Fullstack 9 (headless CMS) · arbete mellan `M8` och `M9`

### Vad jag förstått
Fullstack 9: i ett headless CMS skriver redaktörerna innehållet, och appen hämtar det via ett API och bestämmer själv hur det visas. Hos oss är det bara API:t som pratar med Contentful, och Vue får datan via GraphQL. API:t cachar innehållet i 60 sekunder och en webhook med hemlighet tömmer cachen när något publiceras. Rich text mappas till en begränsad form i stället för att rendera HTML direkt, vilket skyddar mot XSS.

### Var det syns i mitt arbete
Fullstack 9: jag satte upp Contentful själv i samband med veckans workshop, för att förstå hur ett headless CMS fungerar i praktiken. Jag committade det inte, eftersom jag jobbade den veckan och inte hann göra en PR, så det finns ingen egen pekare i teamrepot. Teamets implementation från samma vecka, som min förståelse ovan bygger på: [PR #171](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/171) (CMS-lagret i GraphQL-API:t), [PR #172](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/172) (webhooken med hemlighet) och [`docs/decisions/cms.md`](decisions/cms.md).

### Kvar att förstå
Vad som händer med en notis som länkar till en guide när guidens slug byts.

### Siktar på VG
Nej.

## Vecka 48 – Rendering, prestanda och struktur
**Kursmål:** Fullstack 6 (rendering) · Fullstack 7 (prestanda och struktur) · arbete mellan `M9` och `M10`

### Vad jag förstått
Fullstack 6: vi använder klientrendering (CSR). Nginx skickar samma `index.html` för alla adresser och Vue ritar sidan i webbläsaren. Det är enkelt att driftsätta, men den som inte kör JavaScript, till exempel vissa sökmotorer, ser bara ett tomt skal. SSR eller SSG hade löst det men kräver en server eller ombyggen när innehållet ändras.

Fullstack 7: prestanda handlar om vad användaren väntar på. Komprimerade filer och att rubriken ritas utan att vänta på GraphQL gör att sidan känns snabbare. Teamet satte en budget i Lighthouse som får göra CI rött, så att prestandan inte blir sämre utan att någon märker det.

### Var det syns i mitt arbete
Fullstack 6 och 7: ingen egen PR mellan `M9` och `M10`. Teamets arbete från veckan: renderingsbeslutet i [`docs/decisions/rendering.md`](decisions/rendering.md) och prestandabudgeten i [`lighthouserc.json`](../lighthouserc.json).

### Kvar att förstå
Hur man mäter prestanda för en riktig användare och inte bara i Lighthouse.

### Siktar på VG
Nej.

## Vecka 49 – AI i flödet
**Kursmål:** Fullstack 19 (argumentera för val av API, databas och säkerhet) · arbete mellan `M10` och `M11`

### Vad jag förstått
Veckans tema var AI i flödet. Teamet lade till en AI-granskning som kommenterar på PR:ar men aldrig blir röd. Den är ett förslag och inte en spärr, eftersom en språkmodell kan ha fel och då inte ska få stoppa en merge ([`ai-granskning.md`](decisions/ai-granskning.md)).

Fullstack 19, sammanfattning av vecka 41, 42 och 46:

**API: GraphQL för listorna, REST kvar för inloggning och bilder (vecka 42).** Listvyerna behöver olika fält ur flera tabeller, och med GraphQL väljer klienten själv vad den hämtar. Risken är N+1, som DataLoader löser genom att samla frågorna. Inloggning och bilduppladdning är enkla anrop som inte vinner något på GraphQL, så de ligger kvar på REST. Priset är att vi har två API-stilar att underhålla. Jag hade bytt om tour-detail-vyn inte kan få samma fält och tester via GraphQL ([`api-stil.md`](decisions/api-stil.md)). Att klienten når båda via samma origin, genom Nginx-proxyn jag byggde i PR #82, gör att det inte behövs någon CORS-konfiguration.

**Databas: Postgres är källan, MongoDB är en läskopia av turloggarna (vecka 41).** Användare, guider och turer har relationer och behöver constraints, vilket Postgres är bra på. Turloggarna läses alltid tillsammans med sin tur, och där passar ett dokument. Vi flyttade aldrig skrivningarna till Mongo, så Postgres är fortfarande sanningen. Priset är dubbel data och att borttagna turer kan ligga kvar i Mongo. Jag hade bytt till Mongo som källa först när all CRUD och seed går mot Mongo och testerna visar samma resultat ([`databas.md`](decisions/databas.md), första versionen i PR #65).

**Säkerhet: scrypt för lösenord och token i minnet (vecka 46).** Jag valde scrypt för att det finns inbyggt i Node, så vi slipper ett extra paket, och för att OWASP:s Password Storage Cheat Sheet rekommenderar det med N = 2^17, r = 8, p = 1. Nodes standard är N = 2^14, vilket är åtta gånger billigare att gissa mot. Alternativet var bcrypt, som kräver ett paket. Token ligger i en variabel i minnet i stället för i `localStorage`, så ett XSS-skript inte kan läsa den. Priset är att man loggas ut när man laddar om sidan. Det skulle jag lösa med en refresh-token i en httpOnly-cookie. Token gäller en timme i stället för 30 dagar, så en stulen token slutar fungera snabbt ([PR #151](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/151), [`security.md`](security.md)).

### Var det syns i mitt arbete
Fullstack 19: vecka 41, [PR #65](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/65) och [`databas.md`](decisions/databas.md). Vecka 42, [PR #82](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/82) (proxy och samma origin) och [`api-stil.md`](decisions/api-stil.md). Vecka 46, [PR #151](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/151) (lösenord och token), med koden i [`api/src/lib/password.js`](../api/src/lib/password.js) och [`client/src/lib/token.ts`](../client/src/lib/token.ts). Ingen egen PR mellan `M10` och `M11`.

### Kvar att förstå
Vilken kod som är okej att skicka till en extern AI-tjänst.

### Siktar på VG
Ja, Fullstack 19.

## Vecka 50 – Tekniska motiveringar
**Kursmål:** fri post · arbete mellan `M11` och `M12`

### Vad jag förstått
Att motivera en kontroll är något annat än att beskriva den. Jag valde Kvalitet-jobbet och fick skriva vad det stoppar, vad det inte ser, vilket alternativ vi valde bort (en pre-commit-hook) och vad det kostar. Det jag inte hade tänkt på innan var att lint och formatkontroll bara körs i klienten, så API-koden typkontrolleras men lintas inte.

### Var det syns i mitt arbete
Min tekniska motivering: [`docs/teknisk-motivering.md`](https://github.com/1sa1asdev/Hasta-la-vue-lta-ISAIAS/blob/teknisk-motivering/docs/teknisk-motivering.md) i min fork, skriven 2026-12-11.

### Kvar att förstå
Om vi borde utöka lint till API:t eller inte.

### Siktar på VG
Nej.
