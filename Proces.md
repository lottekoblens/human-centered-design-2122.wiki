## Week 1

Om de opdracht goed uit te kunnen voeren, ben ik eerst gaan kijken naar hoe mensen die slecht kunnen zien een screen reader gebruiken. Alleen door dat te begrijpen, kan ik iets gaan ontwerpen wat Larissa goed kan gebruiken.

### De screen reader

Een screen reader leest als het ware voor wat er op een wat hij in de browser tegenkomt. Zo vertelt hij bijvoorbeeld hoeveel headers, links en formulieren er op een pagina te vinden zijn. Daarna kan de gebruiker door de pagina heen navigeren door de tab-toets, pijltjes, enter, escape etc. te gebruiken. Het is van groot belang dat je HTML semantisch correct is opgebouwd, zodat bijvoorbeeld de heading levels kloppen en iemand met een screen reader daar gemakkelijk door kan navigeren. 

Daarbij is belangrijk om na te denken over ALT-teksten voor afbeeldingen. Is het van belang dat er bij een afbeelding een ALT-tekst staat, dus is de afbeelding belangrijk of is hij er alleen voor de vormgeving. Als de afbeelding van belang is dan is het ook belangrijk om een goede omschrijvende ALT-tekst toe te voegen, zodat iemand met een screen reader ook kan begrijpen wat er op de afbeelding te zien zou zijn. Als de afbeelding niet belangrijk is en er alleen is voor de vormgeving dan kan je het beste een lege ALT-tekst aan de afbeelding toevoegen (niet de ALT-teskt weglaten, want dan wordt de bestandsnaam van de afbeelding door de screen reader voorgelezen).

Vandaag heb ik wel een kleine opzet gemaakt voor een heel eenvoudig trainingsschema. Dit heb ik gemaakt in een tabel waarbij is gebruik maak van scopes, omdat tabellen hierdoor met een screen reader beter leesbaar worden. Maar omdat ik nog niet weet hoe een trainingsschema van Larissa er normaal uit ziet, kan ik voor nu ook nog geen goed concept bedenken. Daarom stel ik een paar vragen op die ik aan Larissa wil stellen, waardoor het mij goed duidelijk wordt hoe een trainingsschema normaal in elkaar zit e.d.

```html
<table>
        <caption>Trainingsschema voor 01-01-2022 tot en met 01-02-2022</caption>
        <tr>
            <th scope="col">Weken</th>
            <th scope="col">Maandag</th>
            <th scope="col">Dinsdag</th>
            <th scope="col">Woensdag</th>
            <th scope="col">Donderdag</th>
            <th scope="col">Vrijdag</th>
            <th scope="col">Zaterdag</th>
            <th scope="col">Zondag</th>
        </tr>
        <tr>
            <th scope="row">01-01-2022 t/m 08-01-2022</th>
            <td>Rustdag</td>
            <td>1,5 uur fietsen</td>
            <td>1,5 uur krachttraining</td>
            <td>Rustdag</td>
            <td>1,5 uur fietsen</td>
            <td>1,5 uur krachttraining</td>
            <td>Rustdag</td>
        </tr>
        <tr>
            <th scope="row">09-01-2022 t/m 16-01-2022</th>
            <td>Rustdag</td>
            <td>1,5 uur fietsen</td>
            <td>1,5 uur krachttraining</td>
            <td>Rustdag</td>
            <td>1,5 uur fietsen</td>
            <td>1,5 uur krachttraining</td>
            <td>Rustdag</td>
        </tr>
        <tr>
            <th scope="row">17-01-2022 t/m 24-01-2022</th>
            <td>Rustdag</td>
            <td>1,5 uur fietsen</td>
            <td>1,5 uur krachttraining</td>
            <td>Rustdag</td>
            <td>1,5 uur fietsen</td>
            <td>1,5 uur krachttraining</td>
            <td>Rustdag</td>
        </tr>
        <tr>
            <th scope="row">25-01-2022 t/m 01-02-2022</th>
            <td>Rustdag</td>
            <td>1,5 uur fietsen</td>
            <td>1,5 uur krachttraining</td>
            <td>Rustdag</td>
            <td>1,5 uur fietsen</td>
            <td>1,5 uur krachttraining</td>
            <td>Rustdag</td>
        </tr>
    </table>
```

### Vragen voor Larissa

1. Hoe ziet een trainingsschema eruit?
2. Hoe denk jij dat een trainingsschema het beste opgebouwd kan zijn om het goed te kunnen lezen met een screen reader?
3. Wat zijn de belangrijkste onderdelen uit je trainingsschema (dus de onderdelen waar je gemakkelijk naartoe wilt kunnen navigeren)?
4. Hoe gebruik je zelf je screen reader, wat zijn je belangrijkste shortcuts?

### Test 1

De eerste test was eigenlijk grotendeels een kennismaking met Larissa. Ik ben veel over haar te weten gekomen en bepaalde voorkeuren van haar wat ze fijn zou vinden voor het trainingsschema zijn goed aan het licht gekomen. 

* Braille bord (leesregel) gebruikt ze bijna nooit
* Ze wil niet al 3 maanden verder hebben dat gepland staat wanneer ze krachttraining heeft e.d.  Ze voelt zelf aan wat haar lichaam nodig heeft en daar gaat ze dan ook op trainen.
* Ze wil snel de info die ze nodig heeft kunnen vinden (ook tijdens een training wat er in die training gedaan moet worden)
* Ze gebruikt graag de tab-toets
* Ze vindt het fijn om te weten wanneer ze vrij is
* Screen reader in het Nederlands
* Skip-links vindt ze zelf erg fijn
* H-toets om te kijken hoeveel en welke headers er zijn, i-toets voor de lijsten
* Ze wilt makkelijk kunnen navigeren

Ze houdt tevens zelf haar voortgang van de trainingen bij in haar notities. Dit is een leuk onderdeel wat ik zou kunnen verwerken in het schema, zodat zij per training overzichtelijk kan bijhouden wat ze heeft gedaan.

## Week 2

Deze week ben ik aan de slag gegaan met de opzet van het trainingsschema. Ik heb het schema nu voor 2 maanden uitgewerkt en heb ervoor gekozen om de dagen in een lijst neer te zetten in plaats van in een tabel. Een lijst is namelijk makkelijker voor haar te bekijken, omdat ik daarbij veel ruimte kan toevoegen tussen de elementen van de lijsten zodat zij daar het onderscheid nog tussen zou kunnen zien. 
Verder heb ik de pagina voor de dagen ook voor 1 dag uitgewerkt. Hierop staat wat voor training ze die dag heeft en heeft ze de optie om notities van die training bij te houden. Hetgeen wat zij dan heeft ingevuld, wordt vervolgens dan neergezet op de pagina van die dag. Dit zorgt ervoor dat zij de notities van haar trainingen makkelijker kan terugvinden.

<img src="https://github.com/lottekoblens/human-centered-design-2122/blob/main/public/images/home.png" width="600">
<img src="https://github.com/lottekoblens/human-centered-design-2122/blob/main/public/images/dag.png" width="600">

Verder heb ik gebruik gemaakt van ```tabindex``` zodat ik ervoor zorg dat alle elementen waarbij ik wil dat ze er naartoe kan navigeren met de tab-toets, dit ook het geval is.

### User scenario

_User scenarios describe in detail what users do on a website and specifically why they do it. A user scenario is like a short story of a person who visits a website witha certain motivation and a specific goal in mind. A good user scenario includes all information that is relevant to the process the user undergoes in order to reach his or her goal, and nothing more._

* Wie is Larissa? 
Larissa is een energiek persoon. Ze ziet nog maar 1%. Ondanks dat ze zo weinig ziet, is ze erg zelfstandig. Tevens is ze een topsportster en doet ze aan baanwielrennen. 

* Wat wil Larissa bereiken op mijn site?
Larissa wil haar trainingsschema goed kunnen inzien. Hierbij is het belangrijk dat ze de planning van vandaag heel snel ziet, omdat dat vaak is wat ze op gaat zoeken. Wil ze toch van een andere dag de planning zien, dan wil ze dit ook gemakkelijk kunnen vinden.

* Hoe gaat Larissa haar doel bereiken?
Larissa maakt gebruik van een screen reader. Hiermee zal ze dan dus ook door de site heen navigeren. 

* Waarom komt Larissa op mijn site en niet op een ander?
Larissa komt op mijn site, omdat ik het voor haar makkelijk maak om haar planning voor een specifieke dag in te zien.

### Voorbereiding test 2

In deze test wil ik erachter komen of Larissa de navigatie door het trainingsschema prettig vindt. Daarbij ben ik ook erg benieuwd of ze de optie om notities toe te voegen een goede toevoeging vindt of niet. 

Het plan voor tijdens de test is om haar het volgende te laten doen: Kijk wat voor training je hebt op 2 juni 2022.

### Test 2

Test twee is goed gegaan. Ik heb Larissa gewoon door het schema heen laten gaan zonder dat ik er iets bij vertelde. Ik heb haar het schema zelf laten ontdekken, zoals ze dat normaal ook zou doen met een website. Wat heel erg fijn was, is dat Larissa eigenlijk uit zichzelf volledig hardop denkt. Hierdoor krijg je goede feedback terug en weet je wat in haar gedachten om gaat bij het gebruik van het schema. De volgende punten kan ik nog verbeteren:

- Voeg een zoekfunctie toe om naar een specifieke dag te gaan:
Een maand invullen en dan een week kiezen
- Je kan eventueel een optie toevoegen om een maand/jaar te kiezen
- Als je van een dag terug gaat naar het maandoverzicht dat je focus dan nog op de dag zit waar je net bent geweest
- Vandaag en morgen zijn eigenlijk het belangrijkst. Wat ze tijdens een training moet doen, bekijkt ze alleen op de dag zelf. Voor de volgende dag bekijkt ze waar en hoe laat ze ergens moet zijn. (dus ik kan haar bijvoorbeeld laten beginnen op de dag van vandaag)
- Op de dag pagina kloppen de headings nog niet helemaal
- Bij textarea nog een label toevoegen
- Een knop naar de dag van vandaag is ook een goede optie om toe te voegen