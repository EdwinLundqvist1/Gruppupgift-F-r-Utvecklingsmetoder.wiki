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