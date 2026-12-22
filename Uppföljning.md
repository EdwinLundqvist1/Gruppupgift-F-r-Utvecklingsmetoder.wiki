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
  och belopp bredvid knappen Avboka. Se [pull request #22](https://github.com/EdwinLundqvist1/Gruppupgift-F-r-Utvecklingsmetoder/pull/22).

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
- Vi lade till automatiska tester för lediga tider och kundmatchning
  i [pull request #23](https://github.com/EdwinLundqvist1/Gruppupgift-F-r-Utvecklingsmetoder/pull/23).

**2026-12-17 – Dagens intäkter (issue 8)**

- Vi lade till dagens intäkter på bokningssidan och återanvände datumväljaren så att salongsägaren kan se intäkter för andra dagar.
- Vi räknar varje betalning på dagen då den registrerades och använder beloppet som sparades vid betalningen. Obetalda bokningar räknas inte med.
- Vid manuell testning visades 0 kr före betalning, 450 kr efter betalning och 0 kr när vi bytte till ett datum utan betalningar.

**2026-12-20 – Frisörens schema (issue 25)**

- Utifrån önskemålet vid avstämningen den 17 december lades ett frisörfilter till i dagskalendern. Ronny, Kim, Laila eller Alla kan väljas, och bokningarna visas för valt datum i ordning efter starttid.
- Filtreringen ändrar bara kalenderns visning; befintliga bokningar och betalningar påverkas inte.
- Fem nya automatiska tester lades till med Vitest. Samtliga 26 tester, lint och produktionsbygget godkändes lokalt.
- Lösningen skickades till Staging för granskning i [pull request #26](https://github.com/EdwinLundqvist1/Gruppupgift-F-r-Utvecklingsmetoder/pull/26).

## Avstämning den 17 december 2026

[Avstämningen och halvtidsretron på sidan Reflektion](https://github.com/EdwinLundqvist1/Gruppupgift-F-r-Utvecklingsmetoder/wiki/Reflektion#avstämningen-2026-12-17) beskriver vilka som deltog, hur riskerna förändrades och vilka åtgärder vi bestämde.

## Avslutande retro

**Datum:** 22 december 2026  
**Med:** Armin, Edvin, Hamid och Fredrik

### Åtgärderna från halvtidsretron

| Vad vi bestämde den 17 december | Vad vi såg vid slutet av projektet |
| --- | --- |
| Alla skulle ta ett eget kort och öppna en pull request före slutdemon. | Alla fem i projektgruppen öppnade minst en pull request. När vi tilldelade kort direkt och skrev till varandra i Teams blev det tydligare vem som skulle göra vad. |
| Vi skulle följa upp fördelningen i början av varje arbetspass. | Det fungerade vissa dagar. Andra dagar fick var och en själv ta reda på vad som behövde göras. |
| Vi skulle granska pull requests samma dag och följa upp kön i slutet av varje arbetspass. | Vi granskade frisörfiltret i [#26](https://github.com/EdwinLundqvist1/Gruppupgift-F-r-Utvecklingsmetoder/pull/26) samma dag. Självbokningen i [#23](https://github.com/EdwinLundqvist1/Gruppupgift-F-r-Utvecklingsmetoder/pull/23) fick vänta tre dagar. Vi saknade en gemensam sluttid för att gå igenom kön, men båda ändringarna kom med till demon. |
| Vi skulle prioritera frisörens schema först, sedan dagens intäkter och sist självbokningen. | Vi visste vad vi kunde välja bort om tiden blev knapp. Vi hann få med alla tre funktionerna till demon. |
| Vi höjde WIP-gränserna från två till tre kort i *In progress* och från ett till två i *In review*. | Fler kunde arbeta med egna kort samtidigt. Vi såg också att ett kort kunde vänta på granskning i flera dagar även med den nya gränsen. |

### Plus: vad fungerade bra?

- Tavlan och den löpande dokumentationen i GitHub gjorde att vi kunde fortsätta där andra hade slutat, även när vi arbetade olika tider.
- Tydliga acceptanskriterier gjorde det lätt att dela upp en user story i uppgifter och testa resultatet.
- Alla fick bidra. När en gruppmedlem saknades vid slutdemon kunde vi fördela om presentationen och täcka upp för varandra.

### Minus: vad kan bli bättre?

- Det tog tid att fördela vissa kort i början. Vi kunde ha tagit kontakt med varandra tidigare i Teams.
- Vi gjorde grundläggande kodgranskningar, men det var ibland oklart vem som skulle ta nästa granskning.
- Vid försöket med mobbprogrammering var vi bara två. Vi lade tid på att komma igång och blev lätt sittande i väntan på kodförslag vid samma dator.

### Varför blev det så?

Vi kände inte varandra så väl i början och drog oss ibland för att be någon ta en uppgift. Vi hade olika scheman och några arbetade vid sidan av studierna. När en av oss både tilldelade ett kort och skickade ett meddelande i Teams visste mottagaren direkt vad nästa steg var.

Vi kopplar därför problemen främst till hur vi organiserade arbetet. Kanban-tavlan visade att ett kort väntade på granskning, men vi hade ingen tydlig rutin för vem som skulle ta det eller när vi skulle följa upp det.

### Hade en annan metod passat bättre?

Daily Scrum hade kunnat ge oss ett regelbundet tillfälle att fånga upp hinder. Med våra olika scheman hade det varit svårt att samlas varje dag. Kanban passade oss bra under den korta projekttiden eftersom vi kunde arbeta vid olika tider och prioritera om efter återkopplingen. I ett längre projekt med gemensamma arbetstider hade vi gärna provat Scrum med gemensamma sprintmål.

### Till nästa projekt

- Behåll Kanban-tavlan, de tydliga acceptanskriterierna och den löpande dokumentationen.
- Fördela de första korten vid projektstart och bestäm vem som håller ihop kundkontakt, granskningar och wiki.
- Boka korta avstämningar i Teams på tider då alla har möjlighet att delta.
- Utse en granskare när ett kort flyttas till *In review* och följ upp väntande pull requests vid nästa avstämning.
