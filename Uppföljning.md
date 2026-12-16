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



## 16 december 2026 – Bokningsfunktion (Issue #2)

### Genomfört arbete
Vi har implementerat en bokningsfunktion där personalen kan
välja kund, frisör, behandling, datum och starttid. Bokningarna
visas i en dagskalender och sparas i localStorage.

### Beslut och motivering
- Vi lade till fem minuters buffert efter varje behandling
  för att minska risken för tidsoptimism.
- Vi ersatte en dropdown-lista med ett sökfält eftersom
  kundvalet annars skulle bli svårt att hantera vid ett
  större kundregister.
- Vi återanvände sökfunktionen från issue #1 för att
  undvika duplicerad kod.
- Vi strukturerade om komponenterna i separata mappar
  för kunder och bokningar för att göra koden lättare
  att förstå och underhålla.

### Testning och förbättringar
Vi testade bokning, avbokning, tidsberäkning och lagring
efter omstart. Kundsökningen testades även med 1 000
fiktiva kunder.

### Arbetssätt
Issue #2 genomfördes direkt på main. Vi har beslutat att
från och med issue #3 använda pull requests för att
möjliggöra kodgranskning innan ändringar förs in i main.

### Användning av AI
Vi använde AI som stöd vid programmering, felsökning,
testning och diskussioner kring kodstruktur. Vi prioriterade
läsbar och lättförståelig kod.

[Issue #2](https://github.com/EdwinLundqvist1/Gruppupgift-F-r-Utvecklingsmetoder/issues/2)