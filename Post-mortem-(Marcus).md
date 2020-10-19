# Post mortem (Marcus)

### Inledning

Målet med projektet är att skapa Conway's Game of Life i Java med hjälp av objektorienterad programmering. Syftet är att introduceras till objektorienterad programmering och dess viktigaste koncept &ndash; klasser/objekt, inkapsling, arv och polymorfism.

Arbetet utförs i en grupp bestående av två personer:
* Malte ([Mafrans](https://github.com/Mafrans))
* Marcus (jag 😎) ([marcusbillman](https://github.com/marcusbillman))

Vi delade upp arbetet och implementerade olika delar av programmet samtidigt, commitade till samma repository och merge:ade ihop våra ändringar när det behövdes.

Conway's Game of Life är en simulering som startar med ett slumpgenererat tvådimensionellt rutnät (_bräde_ eller _grid_) bestående av _celler_, antingen levande eller döda. Vid varje tidssteg (även kallat _generation_) avgörs vilka celler som ska leva och dö utifrån en uppsättning regler.

**Regler ([_Conway's Game of Life_, Wikipedia](https://sv.wikipedia.org/wiki/Game_of_Life)):**

> 1. En cell föds om den har exakt tre grannar. Som grannar räknas direkt intill-liggande rutor horisontellt, lodrätt eller diagonalt.
> 2. En cell dör om den har färre än två grannar (isolering) eller om den har fler än tre grannar (trängsel).

> I övrigt förblir cellen oförändrad.

### Bakgrund

Projektets planeringsarbete började med att vi identifierade väsentliga delar från den engelska Wikipedia-artikelns beskrivning av spelet. Substantiv var möjliga klasskandidater eller attribut, verb var kandidater till metoder. Sedan rangordnade vi kandidaterna och avgjorde vilka som är centrala klasser (ex. _cell_, _grid_, _rule_) och vilka som är attribut till klasserna (ex. _state_, _step_, _neighbor_).

Sedan avgjorde vi vilken relation de olika klasserna behöver ha, vilken klass som har vilka metoder, hur information skickas mellan klasserna och vilken klass varje nödvändigt attribut hör till. Vi gjorde en mindmap på en whiteboard-tavla och överförde sedan strukturen i ett [klassdiagram](https://raw.githubusercontent.com/Mafrans/GameOfLife/master/class-diagram.png) med hjälp av [diagrams.net](https://www.diagrams.net/). Vi utgick sedan efter detta diagram när vi programmerade och implementerade dem metodiskt en efter en.

Detta projekt var en övning i objektorienterad programmering, vilket vi använder oss av bland annat eftersom
* det låter oss bryta isär koden i modulära, abstrakta och mer lättlästa delar
* det förenklar felsökning då man vet vilken klass felen kommer ifrån
* det håller struktur i arbetsprocessen
* det kräver att man ordentligt tänker igenom sitt programs data och funktionalitet och får en klar blid av det
* det låter en använda arv, så att man kan återanvända kod på ett enhetligt sätt

### Positiva erfarenheter

Det har var första gången jag arbetade med någon samtidigt i samma repository, och jag tycker att det har gått väldigt bra. Grupparbetet var strukturerat och jag visste alltid vad jag behövde göra. Vi kommunicerade om vilka ändringar vi gjort och försökte se till så att vi inte redigerade samma fil samtidigt. Det hände dock några gånger ändå, men det fixades enkelt med IntelliJ:s konflikt-redigerare. Jag gillade också att det var tydligt hur mycket framsteg som vi gjort eftersom det alltid syntes vilka klasser som var klara och vilka som hade fel som behövde åtgärdas.

Det här var också mitt första "riktiga" program gjort med objektorienterad programmering. Malte är mer erfaren än mig, så han tog de flesta av de slutliga besluten Vi arbetade oss igenom flera revisioner av klassdiagrammet. Jag tycker att strukturen med klasser blev väldigt organiserad. Funktionaliteten blev tydligt uppdelad i olika klasser och namngivningen blev tydlig; till exempel reglerna som delades upp i egna klasser (`OverpopulationRule`, `UnderpopulationRule` och `ReproductionRule`) men som alla extend:ar från gränssnittet `Rule`, varifrån de ärver sin viktiga metod `apply()` (metoden som faktiskt applicerar reglerna och modifierar det nya rutnätet).

Av de saker jag själv gjorde blev jag mest nöjd med hanteringen av spelets fönster. För att vara mitt första projekt med objektorienterad programmering blev jag nöjd med hur jag hanterade instansieringen av `Window`-klassen och hur jag lade till en `KeyListener` (som vi kallar `KeyboardListener`) som fick en referens till instansen av `Window`.

### Negativa erfarenheter

Vissa delar av arbetet gjorde Malte på egen hand, såsom optimering och multithreading. Den negativa erfarenheten här var att jag vid vissa tillfällen inte hängde med i detaljerna kring besluten han tog. Jag förstår programmet i övrigt, men just datastrukturerna och logiken kring vilka celler som lagras är jag inte helt på det klara med. För att undvika detta i framtiden bör jag ställa fler frågor när jag känner mig osäker samt läsa och verkligen försöka förstå andras kod när det kommer från mer erfarna programmerare.

### Sammanfattning

Detta har varit ett nyttigt och lärorikt arbete för mig. Jag lärde mig hur man ritar upp klassdiagram och hur de kan hjälpa en att få en tydligare bild av logistiken inom ett program. Jag fick mer erfarenhet med objektorienterad programmering och lärde mig särskilt hur man skickar information mellan olika klasser. Jag förstår nu mer konkret hur OOP går till, hur man ska tänka och fördelarna med det. Jag fick också lite erfarenhet av att samarbeta med någon i ett och samma repository, något som jag lärt mig att inte vara rädd för (git-konflikter är oftast inte så läskiga som jag trodde).

Jag tyckte till en början att Conway's Game of Life var överväldigande komplext, men jag insåg genom metodiskt planeringsarbete att det inte är så farligt om man bryter ner det på rätt sätt. Jag är nöjd med slutprodukten (jag tror att Malte är det också, men [du kan verifiera det här](https://github.com/Mafrans/GameOfLife/wiki/Post-mortem-(Malte))). Den följer spelets regler, har ganska bra prestanda och visas korrekt. Det enda som saknas är en klocka som automatiskt avancerar simulationen med jämna tidsintervall samt möjligheten att starta och pausa den klockan. Information om den nuvarande generationen i fönstrets titelrad hade också varit lämpligt.

Jag ser fram emot att fortsätta arbeta med objektorienterad programmering och bli mer bekväm med att använda det i problemlösning och implementation.