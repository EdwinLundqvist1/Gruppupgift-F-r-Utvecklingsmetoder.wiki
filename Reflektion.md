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

[Läs mötesanteckningarna från den avslutande retron den 22 december på sidan Uppföljning.](https://github.com/EdwinLundqvist1/Gruppupgift-F-r-Utvecklingsmetoder/wiki/Uppf%C3%B6ljning#avslutande-retro)

## Så organiserade vi arbetet

Vi valde Kanban för bokningssystemet åt Hårresande AB. Vi hade drygt en vecka fram till slutdemon, olika scheman och en kund vars önskemål kunde ändras när hon såg systemet.

Vi skrev user stories som issues i GitHub Projects och delade upp dem i uppgifter utifrån acceptanskriterierna. I *Backlog* samlade vi arbetet och i *Ready* lade vi kort som gick att börja med. När någon tog ett kort flyttades det till *In progress*. Därefter följde *In review* och *Done*. Vår Definition of Done krävde bland annat uppfyllda acceptanskriterier, granskning av en annan gruppmedlem, godkända kontroller i GitHub Actions och att ändringen hade gått in i `main` via en pull request.

## Samarbete

När vi loggade in vid olika tider kunde vi se vem som arbetade med vilken del av systemet och välja en annan uppgift under tiden. Det räckte ofta att se vilken user story någon hade tagit. Vi behövde inte göra ett eget kort av varje liten kodändring. Vi litade på att den som tog uppgiften löste detaljerna och uppdaterade GitHub.

I början blev några kort ändå liggande. Vi kände inte varandra så väl och tvekade ibland att be någon annan ta en uppgift. När vi kombinerade tilldelningen i GitHub med ett direkt meddelande i Teams blev det tydligt vad personen kunde börja med. Nästa gång vill vi fördela de första korten tillsammans och boka korta avstämningar som fungerar med våra scheman.

## Leveransförmåga

Vi använde tavlan för att se vilka uppgifter som var beroende av varandra. Betalningen i [#5](https://github.com/EdwinLundqvist1/Gruppupgift-F-r-Utvecklingsmetoder/issues/5) behövde till exempel priset från behandlingen i [#4](https://github.com/EdwinLundqvist1/Gruppupgift-F-r-Utvecklingsmetoder/issues/4). Vi lät därför betalningen ligga som utkast medan vi gjorde klart behandlingarna. På så sätt kunde vi lägga tiden där den gjorde att nästa uppgift gick att slutföra.

Vid avstämningen den 17 december prioriterade vi frisörens eget schema före dagens intäkter och självbokningen. Personalen kunde redan ta emot bokningar per telefon, så självbokningen kunde vänta om tiden blev knapp. Vi hann få med alla tre funktionerna till slutdemon.

Vi höjde också WIP-gränserna när fler började arbeta med egna kort. Fler kunde arbeta parallellt, men granskningen kunde fortfarande bli en flaskhals. Vi granskade frisörfiltret samma dag medan självbokningen väntade i tre dagar. Nästa gång vill vi utse en granskare så fort ett kort flyttas till *In review*.

## Kvalitet

Acceptanskriterierna gav oss konkreta saker att kontrollera innan vi flyttade ett kort till *Done*. För [frisörfiltret i #25](https://github.com/EdwinLundqvist1/Gruppupgift-F-r-Utvecklingsmetoder/issues/25) kunde vi välja en frisör, byta datum och kontrollera att rätt bokningar visades i tidsordning. När vi valde *Alla* skulle vi se hela dagens bokningar igen.

De första två ändringarna gick direkt till `main`. Vi införde sedan pull requests via `Staging` och använde GitHub Actions för att kontrollera kodkvalitet, köra tester och bygga appen. Våra kodgranskningar var ganska grundläggande. Därför var det värdefullt att också testa funktionerna manuellt.

Självbokningen visade varför vi behöver jämföra resultatet med varje kriterium. I [#7](https://github.com/EdwinLundqvist1/Gruppupgift-F-r-Utvecklingsmetoder/issues/7) räckte telefonnummer eller e-post, medan appen vid slutdemon krävde båda för att hitta rätt kund. Vi behöver stämma av vilken regel som ska gälla och testa den uttryckligen.

## Hur väl mötte vi Britt-Maries behov?

Vi uppfattade att Britt-Marie var nöjd vid slutdemon. Personalen kunde hitta rätt kund, boka en behandling med rätt pris och tidsåtgång och se dagens schema per frisör. Systemet hindrade överlappande tider för samma frisör. Det gick också att registrera betalstatus och följa dagens intäkter. Betalningarna var simulerade.

Britt-Marie påpekade att samma kund kunde boka hur många klippningar som helst. Det är en annan fråga än om två tider krockar. En kund kan till exempel boka flera lediga tider efter varandra. Vi skulle behöva fråga Britt-Marie hur många framtida bokningar en kund bör få ha samtidigt.

Vi diskuterade också själva möjligheten att införa inloggning så att kunder, frisörer och salongsägare får tillgång till olika funktioner.

## AI som stöd och erfarenheter av mobbprogrammering

Vi använde AI som bollplank när vi delade upp uppgifter och gick igenom lösningsförslag. Vi lät AI generera koden och tog hjälp med GitHub Actions. Vi provade själva hur lösningarna fungerade i appen. När en lång kundlista blev svår att använda bytte vi till sökning på namn eller telefonnummer.

När vi provade mobbprogrammering var vi bara två, så arbetet liknade mer parprogrammering. Det tog tid att komma igång och när vi väntade på kodförslag vid en gemensam dator blev det svårt för båda att bidra aktivt. Vi upplevde att små uppgifter sällan motiverade att hela gruppen lade tid på samma sak.

Vi ser större nytta med att programmera tillsammans när flera behöver förstå en svår del av systemet. Då kan vi resonera om koden medan vi skriver den, lära av varandra och få bättre överblick över projektet.

## När hade Scrum passat bättre?

I ett längre projekt med gemensamma arbetstider hade sprintmål kunnat ge oss tydligare delmål. På Daily Scrum hade vi kunnat upptäcka att en pull request saknade granskare och bestämma vem som skulle ta den.

I det här projektet gjorde Kanban det lätt att prioritera om när önskemålet om ett eget frisörschema dök upp. Vi kunde också arbeta vid olika tider. Under liknande förutsättningar skulle vi välja Kanban igen och redan vid projektstart komma överens om när vi stämmer av och vem som följer upp väntande arbete.
