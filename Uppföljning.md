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

**2026-12-17 – Höjda WIP-gränser**
- När resten av gruppen började ta egna kort arbetade fler personer
  samtidigt. De gamla gränserna (In progress 2, In review 1) passade
  när vi mobbprogrammerade och bara två av oss kodade.
- Vi höjde gränserna till In progress 3 och In review 2, så att alla
  kan ha ett kort var utan att flödet stoppas.
- Vi gick också från mobbprogrammering till att var och en arbetar
  i en egen feature-gren.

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

## Avstämningen 2026-12-17

### Halvtidsretro: Lean Coffee

**Med:** Edwin Lundqvist och Hamid Hamzic

Få personer röster: 1
AI kod röster: 2
Arbetsflöde röster: 2
Mobbprogrammering röster: 1

**Metodvalet**

Vi valde Kanban eftersom det ger oss en tydlig överblick över
projektets uppgifter och gör det enkelt att prioritera arbetet.

Det tog tid att konfigurera GitHub, projektkort och arbetsregler,
men vi upplever att det har gett oss bättre struktur och samarbete.

Vi fortsätter med Kanban och har anpassat våra WIP-gränser
efter gruppens behov.

**Exempel till sidan Reflektion**

Eftersom hela gruppen inte kunde vara på plats blev vår
mobbprogrammering i praktiken mer lik parprogrammering.
Vi upplevde att vi ibland väntade på varandra och valde därför
att fördela arbetet genom egna projektkort och feature-grenar.

Vi märkte även att AI ibland genererade för avancerad kod,
vilket ledde till extra arbete. Därför införde vi en regel
om att prioritera enkel, lättläst kod som alla kan förstå.

**Riskerna**

- **Begränsad närvaro:** Vi höll kontakten via Teams och
  anpassade arbetsfördelningen.
- **Svårförståelig AI-kod:** Vi införde gemensamma regler
  för enkel och läsbar kod.
- **Kod utan granskning:** Vi införde Staging, pull requests,
  skyddade grenar och GitHub Actions.
- **Beroenden mellan uppgifter:** Issue #5 var beroende av
  issue #4, vilket skapade en mindre flaskhals. Vi behöver
  identifiera beroenden tidigare i planeringen.

| Ämne | Röster | Vad tar vi med oss? |
|---|---|---|
| Metodvalet | Obligatoriskt | Vi behåller Kanban och anpassar våra WIP-gränser. |
| Riskerna | Obligatoriskt | Vi följer upp riskerna löpande. |
| Arbetsfördelning | [Fyll i] | Vi arbetar med egna projektkort och feature-grenar. |
| Användning av AI | [Fyll i] | Vi prioriterar enkel och begriplig kod. |
| Kodgranskning | [Fyll i] | Vi använder pull requests och automatiska kontroller. |

### Åtgärder

| Åtgärd | Ansvarig | Så ser vi om den hjälpte | Snabb uppföljning | Issue |
|---|---|---|---|---|
| Använda GitHub Actions och pull requests. | Hamid och Edwin | Alla kontroller godkänns före merge. | Vid varje pull request. | # |
| Säkerställa att AI-genererad kod är lättläst. | Hamid och Edwin | Vi kan förklara koden för varandra. | Vid varje kodgranskning. | # |
| Fördela arbetet genom egna projektkort. | Hamid och Edwin | Minskade väntetider och bättre arbetsfördelning. | Vid daglig avstämning. | # |
