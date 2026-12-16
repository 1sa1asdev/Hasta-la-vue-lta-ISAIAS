# Utpost: rapport

Teamrepo: [MariaMagdalenaRios/Hasta-la-vue-lta](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta) · Skriven mot taggen [`M12`](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/tree/M12) · I teamet: Anastasiia Skachenko, Malena Rios, Negar Baharmand, Osman Said och Isaias

## 1 Utpost före och efter

[`docs/debt.md`](docs/debt.md) på `M12` innehåller 16 skulder, trots att den ursprungliga mallen räknar upp tolv. Alla 16 tas med nedan. Statusen är kontrollerad mot koden 2026-12-15: 13 är betalda, två är delvis betalda och en är kvar.

| #   | Skulden vi ärvde                                         | Status (betald, delvis, kvar) | Var det syns (fil eller PR)                                                                                                                                                                                                              |
| --- | -------------------------------------------------------- | ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Rå SQL används i routes                                  | Betald                        | [PR #153](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/153), [`api/src/routes/guides.ts`](api/src/routes/guides.ts) och [`docs/security.md`](docs/security.md)                                                            |
| 2   | Databasanslutningen är hårdkodad                         | Betald                        | [PR #64](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/64), [PR #112](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/112) och [`api/src/config.js`](api/src/config.js)                                        |
| 3   | HTML från guides renderas direkt                         | Betald                        | [PR #176](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/176), [`RichText.vue`](client/src/components/RichText.vue) och [`GuideCard.vue`](client/src/components/GuideCard.vue)                                              |
| 4   | Alla API-routes är inte skyddade med `requireUser`       | Betald                        | [PR #153](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/153), [`api/src/lib/tourAccess.js`](api/src/lib/tourAccess.js) och routetabellen i [`docs/security.md`](docs/security.md)                                          |
| 5   | API-servern hanterar inte ogiltiga ID:n robust           | Delvis                        | [PR #153](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/153) och [`api/src/routes/tours.js`](api/src/routes/tours.js). Kvar: `GET /api/photos/tour/:tourId` validerar inte ID:t och ger 500 i stället för 400.             |
| 6   | API-helpern kontrollerar inte HTTP-fel                   | Betald                        | [PR #114](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/114) och [`client/src/api.ts`](client/src/api.ts)                                                                                                                  |
| 7   | API-anrop använder flera olika mönster                   | Delvis                        | [PR #151](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/151) och [`client/src/stores/auth.ts`](client/src/stores/auth.ts). Kvar: `ProfileView` och `TourDetailView` använder REST-helpern medan övriga vyer använder urql. |
| 8   | API-fel hanteras inte konsekvent                         | Betald                        | [PR #114](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/114) och [`TourDetailView.vue`](client/src/views/TourDetailView.vue)                                                                                               |
| 9   | `Home` saknar samlad loading- och error-hantering        | Betald                        | [PR #114](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/114) och [`HomeView.vue`](client/src/views/HomeView.vue)                                                                                                           |
| 10  | Profilen hämtar alla turer och filtrerar i webbläsaren   | Kvar                          | [`ProfileView.vue`](client/src/views/ProfileView.vue#L17) och [känd brist 7](docs/known-issues.md). API:et behöver filtrera på inloggad användare; i dag missar profilen egna turer utanför de 50 senaste.                               |
| 11  | `Home` hämtar data som även hämtas av underkomponenter   | Betald                        | [PR #114](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/114) och [`HomeView.vue`](client/src/views/HomeView.vue)                                                                                                           |
| 12  | Auth-token och användare sparas i `localStorage`         | Betald                        | [PR #114](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/114), [PR #151](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/151) och [`client/src/lib/token.ts`](client/src/lib/token.ts)                          |
| 13  | `Tours` använder `get()` men saknar felhantering         | Betald                        | [PR #114](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/114) och [`ToursView.vue`](client/src/views/ToursView.vue)                                                                                                         |
| 14  | Logout använder full browser-navigation                  | Betald                        | [PR #114](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/114) och [`ProfileView.vue`](client/src/views/ProfileView.vue)                                                                                                     |
| 15  | Olika implementationer av knappar                        | Betald                        | [PR #114](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/114); den gamla React-klienten och dess komponenter är borttagna.                                                                                                  |
| 16  | `elevationGain` räknade fel när en mätpunkt saknade höjd | Betald                        | [PR #41](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/41) och regressionstestet i [`client/lib/tours.test.ts`](client/lib/tours.test.ts)                                                                                  |

## 2 Arkitekturen i dag

```mermaid
flowchart LR
    B["Browser"] --> K

    subgraph ACA["Azure Container Apps - staging"]
        K["Client: Vue 3 + Nginx"] -->|"/api, /graphql"| A["API: Express + GraphQL Yoga"]
        A --> P[("PostgreSQL 16")]
        A --> M[("MongoDB 8.2")]
    end

    A -->|"Content requests (when configured)"| C["Contentful CMS"]
    C -->|"Webhook (when configured)"| A
    A -->|"Image metadata"| F["Azure Function: process-image"]

    G["GitHub Actions"] -->|"Build and publish images"| R["GHCR"]
    R -->|"API and client images"| ACA
    G -->|"Deploy staging"| ACA
    G -->|"Deploy function"| F
```

Klienten är en Vue 3-app som byggs med Vite och serveras av Nginx i Azure Container Apps, där Nginx skickar `/api` och `/graphql` vidare till API:et. API:et är en Express-server med GraphQL Yoga och REST-rutter och ansvarar för autentisering, validering och sammansättning av data. En förfrågan går från webbläsaren via Nginx till API:et, som läser PostgreSQL eller MongoDB och vid behov Contentful eller bildfunktionen innan svaret skickas tillbaka till Vue. PostgreSQL 16 är källan för användare, guider, turer, foton och turloggar, medan MongoDB 8.2 innehåller en härledd läskopia av turloggar som GraphQL läser via DataLoader. Contentful är ett externt headless CMS som bara API:et talar med, och den CPU-intensiva bildbearbetningen ligger i Azure Function `process-image` separat från API:et. Lokalt kör Docker Compose fyra containrar med persistenta databasvolymer, medan staging kör motsvarande containrar i en Container App med 0–1 replica och utan persistenta databaser. GitHub Actions kör kvalitet, bygge, integration, säkerhet och prestanda, publicerar images till GHCR och driftsätter API/klient respektive Azure Function i separata jobb.

## 3 Tre beslut vi står för

### 3.1 PostgreSQL är källan och MongoDB är en läskopia

I dag äger PostgreSQL användare, guider, turer, foton och turloggar. MongoDB får en idempotent kopia av varje tur och dess loggpunkter genom `migrate:logs`, och GraphQL läser `Tour.logs` från kopian via DataLoader. Vi valde bort både att flytta hela turdokumentet till MongoDB och att lägga alla data i PostgreSQL med en JSONB-kolumn. Priset är två databaser, duplicerad data, risk för kvarvarande MongoDB-dokument efter raderingar och att REST-listorna fortfarande har sin N+1-profil. Vi står ändå för uppdelningen eftersom den skiljer delade, transaktionskrävande data från stora, tätt sammanhörande loggmängder och eftersom beslutet nu beskriver vad koden faktiskt gör i stället för den ursprungliga framtidsplanen. Läs mer i [`docs/decisions/databas.md`](docs/decisions/databas.md).

### 3.2 GraphQL med urql, codegen och DataLoader

För listor och läsningar använder klienten GraphQL genom `@urql/vue`, genererade dokument och typer från schemat, medan DataLoader batchar uppslag mot användare, guider, foton och loggar. Vi valde bort att stanna på REST för listorna och att flytta allt till GraphQL i ett enda steg; Apollo och en handskriven GraphQL-helper valdes också bort. Priset är två API-stilar: inloggning, bilduppladdning och tills vidare `GET /api/tours/:id` ligger kvar på REST, och den gamla REST-listan har fortfarande N+1-frågor. Vinsterna är mätbara: turlistans svar gick från cirka 288 KB till cirka 6,6 KB, och DataLoader sänkte databasfrågorna för 50 turer från 138 till 4. Det är ett medvetet struktur- och prestandaval där GraphQL används där det ger mest och REST behålls där det ännu inte finns en fullgod GraphQL-väg. Läs mer i [`docs/decisions/api-stil.md`](docs/decisions/api-stil.md).

### 3.3 Contentful som headless CMS

Redaktionella guider och notiser ligger i Contentful och nås bara av API:et, som mappar Rich Text till en begränsad GraphQL-modell, cachar publicerat innehåll i 60 sekunder och rensar cachen via en signerad webhook. Vi valde bort självhostad Strapi och PostgreSQL-only redigering för att slippa driva ytterligare en tjänst, databas, inloggningar och uppgraderingar. Priset är ett externt beroende och viss fördröjning: en missad webhook ger upp till 60 sekunders gammal cache, en känd `guideSlug` är bara text och kan därför sluta matcha en notis efter byte av slug, och om inget tidigare har cachats vid Contentful-avbrott saknar guiden sin brödtext. Vi står ändå för valet eftersom redaktörer kan utkastgranska och publicera utan kodändringar, Rich Text renderas som data i stället för osanerad HTML och hela integrationen är isolerad i [`api/src/cms/`](api/src/cms/). Läs mer i [`docs/decisions/cms.md`](docs/decisions/cms.md).

## 4 Kända brister och vad vi hade gjort annorlunda

De viktigaste bristerna finns samlade och verifierade mot staging i [`docs/known-issues.md`](docs/known-issues.md):

- **Staging tappar data vid omstart (#221).** PostgreSQL och MongoDB saknar persistenta volymer och appen skalas till noll, så konton, turer och foton som skapats i staging försvinner när appen startar om eller driftsätts på nytt.
- **Kallstart ger 502 och tekniska felmeddelanden.** Första besöket efter en inaktiv period kan behöva vänta eller ladda om, och klienten visar ibland rå nginx-HTML i stället för en begriplig feltext.
- **”Mina turer” missar äldre turer.** Profilsidan hämtar turlistan, som bara ger de 50 senaste turerna i hela appen, och filtrerar sedan lokalt i webbläsaren.
- **Bilduppladdningen är ofullständig.** Klienten skickar bara filnamn och mått, filen sparas inte och bilden visas inte efter omladdning. Funktionen skapar dessutom fyra platshållarvarianter i stället för att omforma riktiga bilduppgifter enligt [`docs/decisions/serverless.md`](docs/decisions/serverless.md).
- **Det saknas registreringssida.** `POST /api/auth/register` finns, men nya besökare kan inte skapa konto via gränssnittet.
- **Sessions- och kontoskyddet har kvarvarande luckor.** Det finns ingen hastighetsbegränsning för inloggning och registrering, inga loggar eller larm för misslyckade inloggningar och 401/403, och en stulen token kan inte återkallas före sin timmes utgång.

När staging valdes visste vi inte att skala-till-noll tillsammans med containrar utan volymer skulle radera användardata vid omstart och deploy. Med det vi vet nu hade vi valt en hanterad, persistent PostgreSQL med backup från början, definierat ett krav på överlevnad över omstart och deploy samt testat det innan v1.0. Vi hade också behövt bestämma om kallstart var acceptabelt eller om minst en replica skulle hållas varm. När bildflödet byggdes såg vi inte att funktionen bara producerade platshållarvarianter och att klienten skickade metadata i stället för bildbytes; i stället hade vi först skrivit ett acceptanstest med riktiga bildbytes och först därefter isolerat bearbetningen i en Azure Function. På samma sätt borde profilens användarfråga ha filtrerats på servern från början, och sessionsvalet med token i minnet borde ha följts av ett beslut om en säker förnyelselösning med httpOnly-cookie. Slutligen hade vi velat hålla planerade och implementerade delar tydligare åtskilda i beslutsdokumenten: den tidiga MongoDB-planen beskrev ett mål som inte blev koden, medan den nuvarande lösningen är en verifierad läskopia. Lärdomarna pekar mot att varje arkitekturbeslut ska ha ett körbart acceptanstest för den egenskap som beslutet påstår.

## 5 Kursmålen i repot

| Kursmål                                                                         | Var det syns                                                                                                                |
| ------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Fullstack 10 · Planera och implementera datalagring med SQL och/eller NoSQL     | [`api/src/db/migrate-logs.js`](api/src/db/migrate-logs.js)                                                                  |
| Fullstack 11 · Planera och implementera ett GraphQL-API                         | [PR #79 – GraphQL Yoga och resolvers](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/79)                       |
| Fullstack 12 · Genomföra utveckling i TypeScript inom fullstackutveckling       | [PR #99 – GraphQL Codegen och typade dokument](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/99)              |
| Fullstack 13 · Identifiera och tillämpa AI-verktyg säkert, etiskt och hållbart  | [`docs/ai-in-pipeline.md`](docs/ai-in-pipeline.md)                                                                          |
| Fullstack 14 · Analysera och förebygga OWASP-sårbarheter genom säkra kodmönster | [`docs/security.md`](docs/security.md)                                                                                      |
| Fullstack 15 · Tolka och anpassa AI-genererad kod i valt ramverk                | [PR #206 – AI-genererad höjdprofil, granskad och anpassad](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/206) |
| Fullstack 16 · Genomföra routing och state management i valt ramverk            | [PR #43 – Pinia-store och skyddade routes](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/43)                  |
| Fullstack 17 · Genomföra utveckling av en webbtjänst i valt ramverk             | [PR #114 – Vue som enda klient och tre portade vyer](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/114)       |
| Fullstack 18 · Integrera och arbeta med headless CMS i fullstackprojekt         | [`api/src/cms/contentful.js`](api/src/cms/contentful.js)                                                                    |

## 6 Bidrag per person

Var och en fyller i sitt eget stycke med tre till fem PR:ar.

### Anastasiia Skachenko

- [#44](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/44): införde riktade enhets- och komponenttester samt Vitest-konfiguration för klientens affärslogik och vyer.
- [#64](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/64): lade till MongoDB-anslutning, miljöbaserad konfiguration, health-check och smoke-skript för datamigrering.
- [#99](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/99): konfigurerade GraphQL Codegen och migrerade startsidan och turlistan till typade `useQuery`-dokument.
- [#102](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/102): byggde CI-jobbet Integration med PostgreSQL, MongoDB, seed, loggmigrering och N+1-regressionstest.
- [#195](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/195): utredde och dokumenterade CSR som renderingsstrategi utifrån stagingmätning, SSR/SSG-alternativ och deras kostnader.

### Malena Rios

- [#79](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/79): byggde GraphQL-API:et med GraphQL Yoga: schema, resolvers och en `createTour` som kräver inloggning.
- [#84](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/84): lade till CI-jobbet som bygger Docker-images för API och klient och publicerar dem till GHCR från `main`.
- [#115](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/115): satte upp staging i Azure Container Apps och automatisk driftsättning med OIDC från GitHub Actions.
- [#176](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/176): bytte guidernas HTML mot Rich Text från Contentful och tog bort `v-html` ur klienten (skuld 3).
- [#191](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/191): lade till CI-jobbet Prestanda, där Lighthouse stoppar en PR som går över prestandabudgeten.

### Negar Baharmand

- [#43](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/43): byggde Pinia-storen för sessionen samt inloggningsvyn och sidhuvudet som använder den.
- [#97](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/97): införde DataLoader i GraphQL, vilket sänkte databasfrågorna för 50 turer från 138 till 4.
- [#101](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/101): skrev migreringen av turloggar från PostgreSQL till MongoDB, som kan köras om och kontrollerar antalet.
- [#175](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/175): skrev skriptet som flyttar alla 40 guider till Contentful och gör om HTML till Rich Text.
- [#225](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/225): rättade en kritisk brist: den öppna turlistan visar inte längre användarnas e-post och roll.

### Osman Said
- [#12](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/12): satte upp CI med GitHub Actions, som kör lint, formatkontroll, tester och bygge på varje PR och på `main`.
- [#66](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/66): containeriserade API:et och klienten med varsin Dockerfile, så att projektet blev enklare att köra.
- [#153](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/153): införde validering på serversidan med Zod och central felhantering, så att ogiltig indata ger 400 och oväntade fel inte avslöjar interna detaljer.
- [#206](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/206): anpassade och testade en AI-genererad höjdprofil för turer, bland annat för turer med en enda mätpunkt och för bättre tillgänglighet.
- [#223](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/223): ritade arkitekturskissen i README, som visar hur klient, API, databaser, CMS, Azure-funktionen och CI/CD hänger ihop.

### Isaias

- [#41](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/41): rättade `elevationGain`, som räknade fel när en mätpunkt saknade höjd, och lade till ett regressionstest (skuld 16).
- [#48](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/48): skrev komponenttester med Vue Testing Library för guidelistan, turlistan och turdetaljen, inklusive tomma svar och API-fel.
- [#82](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/82): byggde klientens Docker-image i flera steg, med Nginx som serverar appen och skickar `/api/` och `/graphql` vidare till API:et.
- [#148](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/148): lade till CI-jobbet som driftsätter Azure-funktionen med OIDC och röktestar den efter merge till `main`.
- [#151](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/151): införde scrypt-hashade lösenord, tokens som går ut efter en timme och token i minnet i stället för `localStorage`.
