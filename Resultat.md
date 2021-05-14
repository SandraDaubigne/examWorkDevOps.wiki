 ###  1. Continuous Development 

För att ta reda på varför och hur detta block används har jag använt mig av metoderna: “Online sökningar för generell information om DevOps” och “Praktiskt erfarenhet i form av junior utvecklare på praktikplats”.

#### Varför används detta block inom DevOps?
I detta block finns stegen Plan och Code. Detta block innefattar alltså planering och utveckling. 

För att förstå varför detta block används sökte jag information om vad som var det ursprungliga problemet som detta block försökte lösa. Jag kom fram till att samarbete mellan team var en essentiell fråga, men också samarbete inom team, i detta fallet utvecklingsteamet. De svårigheter som gjorde att DevOps kom med en lösning på detta var att utvecklare inte kunde arbeta i samma kodbas samtidigt. Det blev svårt och buggigt och gjorde det nästintill omöjligt att jobba samtidigt vilket var tidskrävande och blev i längden dyrt och ineffektivt. Lösningen på detta blev att införa versionshanteringssystem som gjorde det möjligt för utvecklare att arbeta i samma kodbas men i olika branscher, tills de var klara med sin uppgift. 

Här planeras oftast det som ska utvecklas, därför hör dessa två ihop som en enhet. Detta block används för att säkerställa att utvecklaren vet vad den ska göra och att hela teamet är med på vad som ska hända.

#### Hur används detta block inom DevOps?
Planering: Här används någon form av planeringsverktyg som tex Jira eller någon annan form av verktyg där det går att skapa en planeringstavla. Dessa kallas oftast för KanBan-board i Jira och används för att lägga upp task eller tickets, detta är uppgifter som ska utföras under processen. Denna tavla används sedan som en kommunicera inom och mellan teamen. Detta gör att det uppfyller en av grundprinciperna med samarbete. 

Kod: Tanken är att utvecklarna lätt ska kunna samarbeta i samma kodbas utan att behöva vänta eller störa varandra. Till detta används oftast git versionshanteringssystem. 

Många planeringssystem som tex Jira har inbyggt att det går att sammankoppla dessa KanBan board med branscher i koden på tex GitHub eller BitBucket. Detta stärker ytterligare blocks funktion då man ser samhörigheten mellan planering och utveckling. (Youtube/Edureka, 2021)

#### Hur appliceras detta block helt eller delvis inom DevOps på Ineras Intygstjänster?

För att svara på denna fråga har jag använt metoden “Praktiskt erfarenhet i form av junior utvecklare på praktikplats”.

Planeringsverktyget som används på Ineras intygstjänster är Jira och Confluence. Utvecklarna kan ta en uppgift från KanBan boarden, som de kallar för “en jira” och sätta sitt namn på den så att de andra ser vilken utvecklare som jobbar på den just nu. Det finns möten varje onsdag som heter Jira-möten, där samlas några enskilda från varje team för att planera och prioritera de uppgifter som satts upp på KanBan boarden. 

Ineras intygstjänster jobbar aktiv med samhörighet mellan teamen genom att ha Standup varje morgon där alla team och alla i teamen möts och berättar vad de ska göra för dagen. Det finns för närvarande utvecklingsteamet, test-teamet, förvaltningsteamet och drift-teamet. 

Inom kod används git lokalt och sedan GitHub till gemensam kod. Utvecklaren gör utifrån sin valda Jira en bransch från den gemensamma kodbasen för att kunna jobba enskilt med sin kod tills uppgiften är genomförd. 

### 2. Continuous Integration / Continuous Testing

För att ta reda på varför och hur detta block används har jag använt mig av metoderna: “Online sökningar för generell information om DevOps” och “Praktiskt erfarenhet i form av junior utvecklare på praktikplats”.

#### Varför används detta block inom DevOps?
För att förstå komplexiteten i detta block kommer jag här att presentera för er de olika perspektiven som detta block har, för att sedan längre ner återgå till frågan om varför detta block används inom DevOps.

I detta block ligger delarna Build och test. Detta block har två namn. Det gestaltas på olika sätt beroende på vart du läser om det just på grund av att detta kan användas på lite olika sätt. Det är också detta block som kopplar samman eller kan kopplas samman mellan Dev och Ops då det befinner sig i själva krysset av evighetstecknet och blir på så sätt en slags synaps mellan dessa två team. Därför presenteras ibland Continious integration som en mittpunkt i figur 4. 

Figur 4 - visar de olika block inom DevOps (Edureka, 2021)


På andra ställen visas detta block på det här sättet, där Continuous Integration består av Build och teststadiet som visas i figur 5.

![](https://www.redhat.com/cms/managed-files/ci-cd-flow-desktop_1.png)

Sedan finns det ytterligare sätt att gestalta detta block på. Här tex så visar det att det kommer mer test efter de tester som ingår i Continuous Integration som visas i figur 6.

![](https://wac-cdn.atlassian.com/dam/jcr:b2a6d1a7-1a60-4c77-aa30-f3eb675d6ad6/ci%20cd%20asset%20updates%20.007.png?cdnVersion=1606)

Nu när vi har tittat på de olika sätt som går att tolka denna avdelning på, så landar vi i att detta block uppfyller ett och samma syfte oavsett hur det hanteras. Detta block handlar om att lösa fortsättningen på problemet inom första block “continuous development” där den största utmaningen låg i själva utvecklingssteget i koden. För det problemet med att jobba i samma kodbas var endast löst så länge de inte satte ihop koden igen.

#### Syftet
I detta block handlar det om att sätta ihop koden igen efter att utvecklarna var klara med sina ändringar. Ett annat ord för detta är integration. Vilket gav namnet Continuous integration. Problemet som låg till grund för varför denna åtgärd ens kom, var problemet med att sätta ihop koden igen. Detta skapade ett uttryck som “merge hell” (Youtube/Fun Fun Functions, 2021). Med detta menas att kodkonflikter uppstod vid mergning av kod-branscher till den stora kodbasen. Dessa var tvungna att lösas manuellt vilket dels var tidskrävande men också otroligt känsligt då hela produkten här var utsatt för hög risk att inte fungera efter att den blivit sammansatt igen. Det är detta som detta block avser att lösa. Lösningen blev CI (Continuous integration). Continuous integration handlar om att så smärtfritt och buggfritt som möjligt sammanföra utvecklarnas ändringar i koden, tillbaka till kodbasen. 

#### Hur används detta block inom DevOps?
Verktyg togs fram för att godkänna koden innan merge och säkerställa att inga buggar tog sig in i huvudkoden. Detta för att säkerställa att standarden höll även när flera kollegor hade gjort ändringar. 

Det blev med Continuous integrations verktyg möjligt att skapa byggen som triggar tester. Dessa tester har som avsikt att skapa en stabil kodbas och endast godkänna kod enligt den standard företaget har satt upp. Först när koden klarat dessa tester får de sammanfogas med den stora kodbasen. På så sätt stoppas kod som inte håller standard. Tester som kan användas i detta syfte varierar men för att nämna några kan det handla om tex codeQuality, kodstandarder, enhetstester, automatiska tester med mera. Viktigt att tänka på här att det är företaget som själva skapar de tester de anser sig behöva för att skydda sin produkt.

#### Hur appliceras detta block helt eller delvis inom DevOps på Ineras Intygstjänster?

För att svara på frågan hur Ineras intygstjänster använder sig av DevOps i detta område har jag samtalat med Matias Wurschmidt-wang, Fullstackutveckare och Arkitekt på Ineras intygstjänster. 

Matias berättar att när koden är klar av en utvecklare så behöver denna kontrolleras av en annan utvecklare vilket görs med en Pull request och att denna tilldelas någon annan i teamet. När denne sedan godkänt Pull Requesten så kan koden mergas in i huvudbranchen. När en merge startas så triggas GitHub Action igång och kör JUnit test, statisk analys, Spotbugs och checkstyle tester. Går alla dessa igenom mergas koden till kodbasen. 

När detta sker triggas en ny pipeline genom en webhook. Detta startar en pipeline i ett annat program som heter Openshift. Inne i Openshift verkar Jenkins som startar ett bygge samt kompilerar koden till en docker image och sedan körs automatiska tester och end to end tester. Varje bygge får en version med byggnummer och versionen sparas undan i GitHub för att kunna spåras, byggas om eller användas till produktionsversion. 

Produkten når där inne i Openshift fram till den testmiljö där test-teamet fortsätter med att testa produkten. 

För att ta reda på vad som händer här så har jag pratat med Anders Johansson, Testare på Nordic Medtest. Han berättar att när de tar vid så körs flera automatiska tester som inte testas av utvecklarna.  De kör även manuella tester. Testarna uppdaterar även kraven som finns inne i planeringsverktyget Confluence om ändringarna i koden påverkat dessa. 

### 3. Continuous Deployment - Release, Deploy och Operate

För att ta reda på varför och hur detta block används har jag använt mig av metoderna: “Online sökningar för generell information om DevOps” och “Praktiskt erfarenhet i form av junior utvecklare på praktikplats”.

#### Varför används detta block inom DevOps?
Detta block används av samma anledning som presenteras i bakgrunden. Detta är det som är själva kärnan eller grundproblemet inom DevOps; att sammanföra det två teamen Dev(utvecklare) och Ops(drift). Detta steg är steget efter kod-integrationen. Mitten av processen har skett och vi är framme i den andra öglan i DevOps; Ops. 

I detta block sker det som har med produktens leverans och produktion att göra och allt det som sedan behöver hanteras när produkten är ute för användning av kund/användare. Det som detta block gör är att se till att den slutgiltliga produken som ska sättas i produktion till användarna/kunden håller vad den lovar. 

##### Hur används detta block inom DevOps?
I detta block använder sig drift av en produktionsmiljö där de lägger upp den kod som utvecklarna levererar. Utvecklarna har nu genom sina noggranna steg pga processen i DevOps alla steg tidigare, lämnat ifrån sig en förhoppningsvis hållbar produkt som håller standarden för att få produceras. I detta block sker själva produktionen av produkten i den produktionsmiljö som företaget har valt. Det är drift som hanterar produktionen och handhar information om serverhallar och sådan hårdvara som eventuellt behövs beroende på produktens storlek. 

#### Hur appliceras detta block helt eller delvis inom DevOps på Ineras intygstjänster?

För att få svar på min frågeställning hur Ineras Intygstjänster använder sig att delar av DevOps workflow i sitt arbete fortsätter samtalet med Matias Wurschmidt-wang, Fullstackutveckare och Arkitekt på Ineras intygstjänster. 

Matias berättar om arbetsflödet och att i detta stadie är vi framme vid något som de kallar för “Stage”. Stage är ett mellanstadium mellan utvecklingsmiljö och produktionsmiljö, där delar av annan kod används för att simulera en sån reell miljö som möjligt utan att använda utvecklingsmiljön. Delar av koden ligger nu istället för Github på BitBucket och Stage-stadiumet sköts helt av Basefarm som är det företag som driftar och hostar produkten. Utvecklarna har inte behörighet i detta stadium även om de är med och samarbetar vid releaser. Drift kör här databasuppdateringar och sammankopplar den nya koden med den så kallade deployment konfigurationen som finns på bitbucket. Efter detta körs en pipeline som levererar applikationerna i produktion och verifieringar görs.  Den nya versionen släpps sedan till användarna. 

### 4. Continuous Monitoring - Monitoring

För att ta reda på varför och hur detta block används har jag använt mig av metoderna: “Online sökningar för generell information om DevOps” och “Praktiskt erfarenhet i form av junior utvecklare på praktikplats”.

#### Varför används detta block inom DevOps?
Detta block används för att säkerställa att produkten håller vad den lovar även efter produktion. När produkten används av användare ute i det verkliga livet är det mycket som kan gå fel. Produkten kan bli överbelastad av för många användare, servrar kan ligga nere och kunden/användarna kommer då inte åt att använda produkten och detta måste finnas övervakning över så att teamet kan agera om något oväntat skulle inträffa. (DevopsCurry, 2021)

#### Hur används detta block inom DevOps?
I detta block används verktyg för att övervaka produkten. Verktygen som används är avsatta för att tex starta larm vid specifika scenarion. Detta steg innefattar också att tex köpa mer utrymme på servrar om produkten växer ut sina befintliga servrar. 

#### Hur appliceras detta block helt eller delvis på Ineras intygstjänster?
För att ta reda på hur detta block appliceras helt eller delvis på Ineras intygstjänster har jag använt mig av metoderna: “Samtal med befintlig personal kring deras arbetsprocess på Ineras intygstjänster.” och “Praktiskt erfarenhet i form av junior utvecklare på praktikplats”.

I detta avsnitt har jag pratat med Ronnie Tellerhag, Senior Technical Engineer, Basefarm. Han är den enda i teamet som sitter på drift och har ensam hand alla delar av denna process. 

Ronnie berättar att Inera äger 9 stycken servrar som ligger i en serverhall. Hans uppgift är att se till att allt fungerar som det ska. Han är även den som är nyckelansvarig vid tidigare steg i processen uppe i Continuous Deployment. Han berättar vidare om deras servrar, att allt är sammankopplat på så sätt om en server ligger nere så startas en annan server och att detta är en säkerhetsåtgärd som företaget har för att produkten alltid ska finnas tillgänglig för kund. Om en server slutar fungera får man dessutom ett error. Han berättar att det finns massa olika checkar satta med olika larm som meddelar om olika avvikelser och hans jobb är att se till att allt fungerar som det ska. 




