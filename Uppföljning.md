## Viktiga beslut

**2026-12-16 – Kunder (issue 1)**
- Kunder sparas i webbläsarens localStorage, eftersom uppgiften inte
  tillåter externa databaser och det räcker för demon.
- Telefonnumret måste vara unikt och visas alltid i kundlistan, så att
  kunder med samma namn (t.ex. tre Anna Andersson) går att skilja åt.
- Bara svenska telefonnummer godkänns (0… eller +46…), eftersom
  salongen bara har kunder i Sverige.
- E-post är obligatoriskt. Med bara telefonnummer är det svårt för
  frisören att veta vilken av kunderna med samma namn det gäller, och
  e-posten kan dessutom användas till marknadsföring.
- Issue 1 pushades direkt till main utan pull request. Vi bestämde att
  ingen kod pushas innan den har granskats, och att vi i fortsättningen
  arbetar i egna grenar med pull requests.
- Vi prioriterar enkel, lättläst kod framför optimerad kod.



**2026-12-16 – Bokningar (issue 2)**
- Bokningar sparas i webbläsarens localStorage, precis som kunderna,
  så att bokningarna finns kvar efter omstart.
- Vi lade till fem minuters buffert efter varje behandling för att
  minska risken för tidsoptimism och förseningar.
- Vid testning insåg vi att en dropdown-lista blir svår att använda
  när kundregistret växer. Vi ersatte därför listan med ett sökfält
  där frisören kan söka på namn eller telefonnummer.
- Vi återanvände sökfunktionen från issue 1 för att undvika
  duplicerad kod.
- Bokningar kopplas till kundens unika id, så att rätt kund
  fortfarande är kopplad till bokningen även om kunden byter namn.
- Vi delade upp komponenterna i separata mappar för kunder och
  bokningar för att göra koden lättare att läsa och underhålla.
- Även issue 2 pushades direkt till main. Från och med issue 3
  arbetar vi i egna grenar med pull requests.



**2026-12-16 – GitHub Actions och arbetsflöde**
- Vi införde GitHub Actions för att automatiskt kontrollera
  kodkvaliteten och att projektet går att bygga vid varje pull request.
- Vi skapade en Staging-gren för att samla och testa ändringar
  innan de förs över till main.
- Vi skyddade både Staging och main så att ändringar måste gå
  genom en pull request och en godkänd pipeline.
- För att merga till main krävs dessutom att minst en annan
  gruppmedlem har granskat och godkänt koden.
- Syftet är att upptäcka fel tidigt och minska risken för att
  felaktig kod påverkar resten av gruppens arbete.

**2026-12-17 – Dubbelbokningar (issue 3)**
- En bokning stoppas om den överlappar en annan bokning hos samma
  frisör samma dag. Bufferten på fem minuter räknas med, och en
  bokning som börjar exakt när en annan slutar är tillåten.
- Vi införde automatiska tester (Vitest) för reglerna kring
  dubbelbokning och kundvalidering. Testerna körs i GitHub Actions
  vid varje pull request mot Staging, och en PR kan inte mergas om
  något test misslyckas.
- Issue 3 var första storyn som gick via en egen gren och en pull
  request mot Staging.
- När vi testade appen upptäckte vi att telefonnummer var svårlästa
  och att två kunder kunde ha samma e-post. Vi tog med det som
  förbättringar i samma PR i stället för att öppna issue 1 igen:
  mobilnummer sparas nu som 070-123 45 67 och e-post måste vara unik.
- Dev-servern låstes till samma port, eftersom kunddatan i
  localStorage annars hamnade på en annan adress och såg ut att
  försvinna.

**2026-12-17 – Höjda WIP-gränser**
- När resten av gruppen började ta egna kort arbetade fler personer
  samtidigt. De gamla gränserna (In progress 2, In review 1) passade
  när vi mobbprogrammerade och bara två av oss kodade.
- Vi höjde gränserna till In progress 3 och In review 2, så att alla
  kan ha ett kort var utan att flödet stoppas.
- Vi gick också från mobbprogrammering till att var och en arbetar
  i en egen feature-gren.


**2026-12-17 – Behandlingar och priser (issue 4)**
- Vi lade till priser och behandlingstider för salongens fem
  behandlingar. Salongsägaren kan själv ändra dessa vid behov.
- Behandlingarna sparas i localStorage så att ändringarna finns
  kvar efter omstart.
- Vi valde att endast tillåta positiva heltal för priser och
  behandlingstider för att förhindra felaktiga värden.
- Bokningens sluttid beräknas utifrån den aktuella
  behandlingstiden inklusive fem minuters buffert.
- Vi använder en gemensam behandlingslista för bokningar och
  betalningar (issue 5) för att undvika att olika delar av
  systemet använder olika priser.
- Vi lade till fyra automatiska tester för behandlingar.
  Samtliga 18 tester godkändes.
- Arbetet genomfördes i en egen feature-gren och skickades
  till Staging genom pull request #14. Pipelinen godkändes.

**2026-12-17 – Betalningar (issue 5)**
- En bokning kan markeras som betald med kort eller Swish. Betalsätt,
  belopp och tidpunkt sparas på bokningen.
- Beloppet sparas när bokningen betalas. Om priset på en behandling
  ändras senare står det belopp som kunden faktiskt betalade kvar.
- Vi lade till en lista över alla obetalda bokningar, oavsett datum,
  så att salongen ser vilka betalningar som saknas.
- Issue 5 var beroende av priserna från issue 4. Vi byggde klart
  betalningen och lät pull requesten ligga som utkast (draft) tills
  issue 4 var mergad, i stället för att gissa hur priserna skulle se ut.
- När issue 4 var klar mergade vi in Staging i vår gren och lade till
  ett test som kontrollerar att rätt belopp sparas.
- Issue 3, 4 och 5 testades tillsammans på Staging och släpptes sedan
  till main i en gemensam pull request med granskning.

**2026-12-17 – Dagens bokningar (issue 6)**

- Vi byggde vidare på dagskalendern från issue 2. Den öppnas på dagens
  datum och visar kund, frisör, behandling och tid i starttidsordning,
  så att frisören snabbt ser vem som ska klippa vem. Datumväljaren
  gör det lätt att planera andra dagar.
- Vi använde betalningsuppgifterna från issue 5 för att visa
  ”Betald” eller ”Obetald” direkt under varje bokningstid. Det gör
  betalstatusen lätt att se. För betalda bokningar visas betalsätt
  och belopp bredvid knappen Avboka.
- Ändringen mergades till Staging i [pull request #22](https://github.com/EdwinLundqvist1/Gruppupgift-F-r-Utvecklingsmetoder/pull/22).

**2026-12-17 – Dagens intäkter (issue 8)**

- Vi lade till dagens intäkter på bokningssidan och återanvände datumväljaren så att salongsägaren kan se intäkter för andra dagar.
- Vi räknar varje betalning på dagen då den registrerades och använder beloppet som sparades vid betalningen. Obetalda bokningar räknas inte med.
- Vid manuell testning visades 0 kr före betalning, 450 kr efter betalning och 0 kr när vi bytte till ett datum utan betalningar.

**2026-12-17 – Självbokning (issue 7)**

- Vi lade till vyn ”Boka själv” så att kunden kan välja behandling,
  frisör, datum och tid på egen hand. Pris och behandlingstid visas
  redan när kunden väljer behandling.
- Vi visar bara lediga framtida tider där behandlingen och fem minuters
  buffert ryms före stängning. När kunden bokar kontrollerar vi att tiden
  fortfarande ligger i framtiden och använder salongens överlappskontroll
  för att förhindra dubbelbokningar.
- Kundvyn och salongsvyn delar samma kundregister och bokningar.
  Uppgifterna sparas i localStorage så att bokningen syns direkt i
  dagskalendern och finns kvar efter omladdning.
- Vi kräver att både telefonnummer och e-post matchar samma kundprofil
  innan den återanvänds. Det minskar risken att bokningen kopplas till
  fel kund och undviker dubbletter när uppgifterna stämmer.
  Bekräftelsen visar bokningsdetaljer utan kontaktuppgifter.
- Ändringen mergades till Staging den 20 december i [pull request #23](https://github.com/EdwinLundqvist1/Gruppupgift-F-r-Utvecklingsmetoder/pull/23), med automatiska tester för lediga tider och kundmatchning.

**2026-12-20 – Frisörens schema (issue 25)**

- Utifrån önskemålet vid avstämningen den 17 december lades ett frisörfilter till i dagskalendern. Ronny, Kim, Laila eller Alla kan väljas, och bokningarna visas för valt datum i ordning efter starttid.
- Filtreringen ändrar bara kalenderns visning; befintliga bokningar och betalningar påverkas inte.
- Fem nya automatiska tester lades till med Vitest. Samtliga 26 tester, lint och produktionsbygget godkändes lokalt.
- Lösningen skickades till Staging för granskning i [pull request #26](https://github.com/EdwinLundqvist1/Gruppupgift-F-r-Utvecklingsmetoder/pull/26).

## Avstämningen 2026-12-17

**Med:** Edwin Lundqvist, Hamid Hamzic

### Vad är klart

Klart enligt Definition of Done: #1 kunder, #2 bokning, #3 dubbelbokningar,
#4 behandlingar och #5 betalning. Två kort blev klara 16 december och tre 17 december.

**Britt-Marie skulle ha sagt:** "Jag är nöjd och vi kan använda det ni har gjort. Men vi vill
kunna se en frisörs schema och boka in tider där."

**Var korten fastnade:** #5 väntade på priserna från #4.

### Halvtidsretro: Lean Coffee

**Metodvalet:** Vi behåller Kanban. WIP-gränserna hjälpte oss att göra klart en story i taget,
men mobbprogrammering fungerade inte när vi bara var två.

**Exempel till sidan Reflektion:** När #5 väntade på #4 startade vi inget nytt kort, utan
hjälpte till med #4. Det som påbörjats blev klart först.

**Riskerna:** se kolumnen Uppföljning på sidan Risker.

| Ämne | Röster | Vad tar vi med oss? |
|---|---|---|
| Metodvalet (obligatoriskt) | – | Vi behåller Kanban med högre WIP-gränser. |
| Riskerna (obligatoriskt) | – | Två risker inträffade och en ny tillkom. Alla har åtgärder. |
| Kod från AI blir svår att förstå | 2 | AI får bara skriva enkel och lättläst kod. |
| Arbetsflödet | 2 | All kod går via pull request och Staging. |
| För få personer på plats | 1 | Vi håller kontakten via Teams. |
| Mobbprogrammering | 1 | Fler tar egna kort i egna feature-grenar. |

**Åtgärder:**

| Åtgärd | Ansvarig | Så ser vi om den hjälpte | Uppföljning |
|---|---|---|---|
| Alla tar ett eget kort och sätter sitt namn på det. | Alla | Alla har en pull request före slutdemon. | Början av varje arbetspass |
| Pull requests granskas samma dag. | Alla | Ingen pull request väntar över natten. | Slutet av varje arbetspass |

### Vad vi ändrade

- Backloggen: #6 frisörens schema först, sedan #8 intäkter och sist #7 kundbokning,
  som vi väljer bort om tiden inte räcker.
- WIP-gränserna höjdes till In progress 3 och In review 2.

**Ändrade risker:** Ny risk: kod pushas till main utan granskning.

## Avslutande retro

[Fylls i efter slutdemon.]
