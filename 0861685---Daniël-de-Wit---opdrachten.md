Opdrachten van Daniël de Wit

# Week 1

## ontwerpuitdagingen, vragen, testontwerp

### Problematische overgangen

1. Onvoldoende > Voldoende
2. Ontwerpprobleem > Ontwerpoplossing
3. Ontwerpen > Verslag
4. 1e jaars > 2e jaars
5. 2e jaars > 3e jaars
6. 3e jaars > 4e jaars
7. Stageplan geschreven > Stagebedrijf vinden
8. Rooster lezen > Lokaal vinden
9. Leeg vel > mindmap
10. Aanmelding studie > Afgestudeerd
11. Alleen > Groepje
12. Thuis > Op school
13. Wanhopig over opdracht > Trots op resultaat
14. Vakantie > In de schoolbanken
15. Beginner > Expert
16. Niet ingeschreven voor Medialab > Ingeschreven bij Barend
17. Slechte probleemstelling > Goede probleemstelling
18. Idee > Concept
19. Geen kennis van doelgroep > Inzichten over doelgroep
20. Hongerig > Propvol

### Vragen aan de doelgroep

1. Hoeveel werk je achter een laptop of computer?
2. Waarom werk je zo lang achter een laptop of computer?
3. Heb je wel eens last gehad van je hand, pols of arm?
4. Wat weet je over RSI of een muisarm?
5. Wanneer zou je naar een dokter gaan voor pijnklachten?
6. Weet je wat de oorzaken zijn van RSI?
7. Weet je hoe je RSI kunt voorkomen?
8. Wat is je werkhouding achter een laptop of computer?
9. Wat is je ideale werkhouding?
10. Hoeveel beweeg je?
11. Hoe gezond eet je?
12. Hoeveel minder of meer zou je achter een computer of laptop willen werken?
13. Werk je met een touchpad of muis?
14. Wat vind je van het touchpad of de muis waarmee je nu werkt?
15. Wat is voor jou de ideale touchpad of muis?
16. Wat vind je van het toetsenbord waar je nu mee werkt?
17. Wat is voor jou het ideale toetsenbord?
18. Hoeveel geld wil je uitgeven aan een muis of toetsenbord?
19. Wat doe je nu om RSI te voorkomen?
20. Wat zou je bereid zijn om te doen voor het voorkomen van RSI?
21. Hoeveel geld wil je uitgeven aan het voorkomen van RSI?

## verken testen met Q Edison

### welke waarneembare gedragingen kan ik bij mijn doelgroep opwekken met de Q Edison?

1. Enthousiasme
1. Negeren
1. Woede
1. Nieuwsgierigheid
1. Blijdschap

## Toepasselijkheid van menselijke maat op drones

### Aspecten waarin de menselijke maat _niet_ van toepassing is op drones

1. Perceptie van spraak en taal 
1. betekenis die mensen aan objecten geven. 
1. Emoties die loskomen bij het herkennen van waarnemingen
1. Voortplanting door middel van geslachtsgemeenschap
1. Liefde voor elkaar / Haat tegenover elkaar

### Aspecten waarin de menselijke maat _wel_ van toepassing is op drones

1. Gewaarworden dat er objecten aanwezig zijn in de ruimte
1. Zintuigen worden nagebootst door middel van sensors die input registreren en meten
1. Reageren op een waarneming door het genereren van output
1. motoriek gebruiken om de wereld om je heen te beïnvloeden
1. motoriek gebruiken om je te verplaatsen in de fysieke ruimte

### Het verschil tussen perceptie en gewaarwording

Gewaarwording is het gebruiken van je zintuigen of als een machine input registreert en meet met sensoren. Perceptie is als je een betekenis geeft aan de input die je registreert, bijvoorbeeld als je mensen ziet en ze herkent als je ouders en daar vertrouwen bij voelt. Een machine kan dit niet. 

# Week 2

## Probleem opdelen

### Stroomdiagram begin-doel situatie

Beginituatie: De bureaustoel staat te laag of te hoog voor een juiste houding achter het bureau en het beeldscherm. Daardoor is het risico op RSI hoog > Gevolg: Een alarm klinkt, een licht gaat branden, er verschijnt een melding op het beeldscherm of de bureaustoel gaat trillen. > Oplossing: De persoon op de bureaustoel versteld zelf de bureaustoel of de bureaustoel wordt automatisch aangepast. > Doelsituatie: De bureaustoel staat op precies de juiste hoogte voor een ideale werkhouding. Het risico op RSI is laag.

### Beschrijving aanname 

Mijn aanname is dat een testpersoon door het ontvangen van hoorbare of visuele feedback de hoogte van een bureaustoel optimaal kan instellen. 

### Beschrijving testopstelling

Een sensor op het beelscherm meet op welke hoogte die staat. Een andere sensor meet op welke hoogte de ogen van de testpersoon zich bevinden. Als er te veel hoogteverschil is wordt er hoorbare - of visuele feedback gegeven. Als het hoogteverschil ideaal is voor een juiste werkhouding is er geen feedback. 

## Testontwerp

### Variabelen

* Hoogte van het beeldscherm > Gecontroleerde variabele
* Hoogte van de ogen van de testpersoon > Onafhankelijke variabele
* Verschil tussen hoogte van het beeldscherm en de hoogte van de ogen van de testpersoon > Afhankelijke variabele

### Manieren waarop dit uit de hand kan lopen

* Er is geen bureaustoel en beeldscherm aanwezig
* De aanwezige bureaustoel past niet bij het aanwezige bureau
* De testpersoon wil niet meewerken

## Arduino vs. Q Edison 

<https://github.com/daan93/ubipsych-beslissers-team4/issues/6>

Ik zou voor toepassingen voor de Arduino kiezen omdat er meer mee mogelijk is. "There's an app voor that" is in dit geval om te vormen naar "There's a sensor for that". Om te spelen en om mensen kennis te laten maken met de Arduino zou ik de Q Edison gebruiken. Als ik later kinderen heb zou ik ze daar zeker mee laten spelen. 

### Arduino: can you feel me?

https://github.com/daan93/ubipsych-beslissers-team4/issues/7

1. Flex Sensor 4.5"
   * SEN-08606
   * $12.95
   * Meet buiging
   * een ster
   * - 
   * Kan gebruikt worden om de buiging van de pols of elleboog tijdens het werken te meten. 
1. SparkFun Humidity and Temperature Sensor Breakout - SHT15
   * SEN-13683
   * $41.95
   * Meet temperatuur en vochtigheid
   * drie sterren
   * Measurement range: 0-100% RH, Temp. accuracy: +/- 0.3°C @ 25°C
   * Kan gebruikt worden om te waarschuwen als temperatuur en luchtvochtigheid in de ruimte het risico op rsi verhoogd.
1. SparkFun Single Lead Heart Rate Monitor - AD8232
   * SEN-12650
   * $19.95
   * Meet hartslag
   * drie sterren
   * - 
   * Kan gebruikt worden om te meten hoeveel stress iemand heeft tijdens het werken, misschien tijd voor pauze
1. SparkFun Barometric Pressure Sensor Breakout - BMP180
   * SEN-11824
   * $9.95
   * Meet temperatuur en luchtdruk
   * twee sterren
   * - 
   * Kan gebruikt worden om hoogte te meten om zo ideale zithouding te bepalen
1. Piezo Vibration Sensor - Large with Mass
   * SEN-09197
   * $2.95
   * meet vibratie
   * een ster
   * Wide dynamic range
   * kunnen we gebruiken om te meten hoeveel iemand beweegt tijdens het werken

# Week 3

## Ontwerpen

### Vul het vacuum

https://www.bma-ergonomics.com/axiasmartactive/

Deze slimme bureaustoel kan verbonden worden met je smartphone. Daardoor kan je via een app de data inzien die je bureaustoel verzamelt en op basis daarvan gezondheidsadviezen krijgen. Als je te lang op je bureaustoel zit zal die bovendien gaan trillen zodat je weer even actief kunt bewegen. Op deze manier kun je RSI en klachten die daarmee gepaard gaan goed voorkomen.

### Voorbij het Vacuum

**Elke student extrapoleert één product naar ten minste twee versies in de toekomst. Welke eigenschappen moet je nu aan je eigen concept veranderen? **

**Welk nieuws moet je in de gaten gaan houden?**

## Prototypen

### Sensor, open u!

Ik gebruik de BMP180, een barometrische luchtdruksensor die ook de temperatuur meet. 

**wat heb je nodig om de sensor te laten werken?**

Een Arduino, twee Arduino libraries en een programma. Daarnaast elektronica om de sensor aan te sluiten. 

**hoe weet je dat je sensor werkt?**

Met behulp van de seriële monitor in de Arduinosoftware kun je met het voorbeeldprogramma zien of er gemeten wordt en wat er gemeten wordt. 

**beschrijf de technische eigenschappen van deze sensor**

De sensor heeft stroom aansluiting nodig (5V) en een ground aansluiting op de arduino. Daarnaast moeten er twee draden aangesloten voor data en het kloksignaal. 

**wat is een alternatief, als je het niet aan de praat krijgt?**

Het kan zijn dat de sensor kapot is, dan kun je een nieuwe kopen want ze zijn niet heel duur. Je kunt ook je experiment aanpassen en iets anders meten. 

# Week 5

## Prototypen

### Firmata

Ik heb de firmata library vanuit de Arduino software naar het Arduino board geüpload. Daarna heb ik de Firmata testapp gedownload en één van de pinnen ingesteld PWM zodat ik een slider kon bewegen. Als ik de slider bewoog zag ik het RX led op de Arduino knipperen. Dit betekent dat er data wordt verzonden naar de Arduino.

### Processing

Om iets meer te kunnen doen wilde ik ook proberen om data naar processing te sturen vanaf de Arduino. Daarvoor heb ik een tutorial gevolgd: https://learn.sparkfun.com/tutorials/connecting-arduino-to-processing. Met de tutorial laat je de Arduino door een programma te uploaden om de zoveel tijd een zin naar de computer sturen. In processing kun je vervolgens de juiste poort uitlezen en de data die de Arduino opstuurt opvangen en weergeven. Daarna heb ik het proces omgedraaid door processing informatie te laten versturen naar de Arduino. Aan de hand van een voorbeeld uit de tutorial kon ik een lampje laten knipperen op de Arduino als ik op het scherm klikte. Deze manier van werken is nuttig voor ons concept omdat we de gebruiker zo de muis kunnen in laten stellen of aan de hand van data van de muis meldingen kunnen weergeven op het scherm. Ook kunnen we data van het scherm combineren met data van een toetsenbord of camera. 

## Analyse

### Aantekeningen

**Theory of mind**

Het duurt zes jaar voordat een kind emoties kan herkennen en daarop kan reageren
Autisten hebben moeite om te reageren op emoties, ze kunnen wel emoties herkennen
Theory of mind vind niet plaats in dieren. 

Theory of mind = de menselijke behoefte om de gedachten van andere (mens of dier) te kunnen lezen. Wannneer je je voorstelt wat een ander waarneemt, voelt of denkt. "Je verplaatsen in het gevoelsleven van een ander" oftewel empathisch handelen. 

Mensen kunnen makkelijk zien waar iemand naartoe kijkt. Computers hebben daar ontzettend veel moeite mee. De interpretatie van oogbewegingen hangt sterk af van cultuur. Om emoties te herkennen zijn alleen de ogen niet genoeg

In abstractie kunnen mensen menselijke interactie herkennen. Onze Theory of Mind is zover ontwikkeld dat we dat overal willen zien. Zonder Theory of mind kun je een verhaal minder goed begrijpen omdat je je niet inleeft in de personages. 

https://www.ted.com/talks/pamela_meyer_how_to_spot_a_liar?language=nl

