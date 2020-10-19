# Post mortem (Marcus)

### Inledning

Målet med projektet är att skapa [Conway's Game of Life](https://sv.wikipedia.org/wiki/Game_of_Life) i Java med hjälp av objektorienterad programmering. Syftet är att introduceras till objektorienterad programmering och dess viktigaste koncept &ndash; klasser/objekt, inkapsling, arv och polymorfism.

Arbetet utförs i en grupp bestående av två personer:
* Malte ([Mafrans](https://github.com/Mafrans))
* Jag, Marcus 😎 ([marcusbillman](https://github.com/marcusbillman))

### Bakgrund

[Conway's Game of Life](https://sv.wikipedia.org/wiki/Game_of_Life) är en simulering som startar med ett slumpgenererat tvådimensionellt rutnät (_bräde_ eller _grid_) bestående av _celler_, antingen levande eller döda. Vid varje tidssteg (även kallat _generation_) avgörs vilka celler som ska leva och dö utifrån en uppsättning regler.

**Regler ([_Conway's Game of Life_, Wikipedia](https://sv.wikipedia.org/wiki/Game_of_Life)):**

> 1. En cell föds om den har exakt tre grannar. Som grannar räknas direkt intill-liggande rutor horisontellt, lodrätt eller diagonalt.
> 2. En cell dör om den har färre än två grannar (isolering) eller om den har fler än tre grannar (trängsel).

> I övrigt förblir cellen oförändrad.

I vår implementation heter reglerna _Reproduction Rule_, _Overpopulation Rule_ och _Underpopulation Rule_.

Projektets planeringsarbete började med att vi identifierade väsentliga delar från den engelska Wikipedia-artikelns beskrivning av spelet. Substantiv var möjliga klasskandidater eller attribut, verb var kandidater till metoder. Sedan rangordnade vi kandidaterna och avgjorde vilka som är centrala klasser (ex. _cell_, _grid_, _rule_) och vilka som är attribut till klasserna (ex. _state_, _step_, _neighbor_).

Sedan avgjorde vi vilken relation de olika klasserna behöver ha, vilken klass som har vilka metoder och hur information skickas mellan klasserna. Denna relation redovisades i ett [klassdiagram](https://raw.githubusercontent.com/Mafrans/GameOfLife/master/class-diagram.png) med hjälp av diagrams.net.

### Positiva erfarenheter



### Negativa erfarenheter



### Sammanfattning

