## Handmatige tests

Handmatige tests zijn belangrijk omdat ze helpen bij het vinden van toegankelijkheidsproblemen die geautomatiseerde tests, zoals een lighthouse test misschien kan missen. Terwijl computers kunnen controleren op enkele problemen, begrijpen mensen de echte gebruikerservaringen beter. Door het uitvoeren van handmatige tests kunnen we zeker zijn dat de website voor iedereen toegankelijk is. Het is als het combineren van technologie met menselijk inzicht voor de beste resultaten.

### Keyboard navigatie test

Sommige mensen kunnen geen muis gebruiken en vertrouwen op het toetsenbord om websites te gebruiken. Het is belangrijk dat websites goed werken met het toetsenbord, zodat iedereen ze kan gebruiken. Dat betekent dat wanneer je op de tab-toets drukt, je in een logische volgorde door de verschillende delen van de website kunt gaan. Belangrijke knoppen en velden moeten zichtbaar worden doormiddel van een focus-ring zodat je kan zien waar je bent op de site. Dit helpt iedereen, inclusief mensen met speciale behoeften, om de website gemakkelijk te gebruiken.

De test voor het gebruik van het toetsenbord op de Funda website ging heel goed. Als je op het toetsenbord de Tab-toets gebruikt om door de website te navigeren, gaat dat in een duidelijke logische volgorde. Het kwam namelijk goed overeen met de visuele stuctuur van de site. Dit is van belang omdat het de gebruikservaring verbetert. Eerst kom je bij de menuknoppen bovenaan, dan ga je naar alle belangrijke dingen op de pagina en tot slot de footer van de pagina, zo kunnen zij het gemakkelijk verkennen.

<img width="1327" alt="Schermafbeelding 2023-11-08 om 17 52 05" src="https://github.com/Naddybs/all-human-wcag-audit/assets/144009698/0af57ea6-903f-4ad5-8ae2-713a877882e4">


Wat ook fijn is, is dat als je met het toetsenbord door de website beweegt, je een duidelijke roze focus-ring ziet om te laten zien waar je bent. Belangrijke dingen worden dus goed gemarkeerd, en dat helpt iedereen om te begrijpen wat er gebeurt.

En als je met het toetsenbord werkt, kun je gemakkelijk op interactieve elementen drukken zoals knoppen. Bijvoorbeeld, als je in het menu "Huren" wilt selecteren, kun je gewoon op de Tab-toets drukken en dan op Enter, en het werkt. Dat maakt de website goed bruikbaar voor iedereen, zelfs als je geen muis kunt gebruiken.
<img width="1258" alt="Schermafbeelding 2023-11-08 om 18 01 26" src="https://github.com/Naddybs/all-human-wcag-audit/assets/144009698/35d969d2-f63d-4b9a-98f2-ff050b7c5379">



Kortom, de Funda website is makkelijk te gebruiken met het toetsenbord, wat bijdraagt aan een betere toegankelijkheid voor alle gebruikers.

### Screenreader test

Een screenreader is een speciale software die wordt gebruikt door mensen met visuele beperkingen. Het leest de tekst op een computer- of telefoonscherm voor en vertaalt deze naar spraak zodat gebruikers kunnen begrijpen wat er op het scherm staat. Een screenreader is belangrijk voor de toegankelijkheid omdat het mensen met visuele beperkingen helpt om websites te gebruiken. Zonder een screenreader kunnen ze de inhoud van een website niet begrijpen of bijvoorbeeld knoppen niet vinden.

ARIA (Accessible Rich Internet Applications) is een hulpmiddel om websites toegankelijker te maken voor mensen met beperkingen. ARIA-labels zijn speciale kenmerken die je aan elementen op een website kunt toevoegen om extra informatie te geven aan schermlezers. Bijvoorbeeld, als een gewoon HTML-element niet genoeg informatie bevat voor een schermlezer om te begrijpen wat het doet, kun je ARIA-labels toevoegen om dit duidelijk te maken.

Ze vertellen de screenreader hoe een element moet worden uitgesproken. Bijvoorbeeld, als er een knop is met de tekst "klik-hier", kun je een aria-label toevoegen om te zeggen; "dit is een knop om te klikken'. Dit helpt de gebruikers van de screenreader om te begrijpen wat de knop doet.

**Belangrijke punten**
1. Controleer afbeeldingen voor de juiste beschrijving(alt-teksten), zodat mensen met een screenreader begrijpen wat er op de afbeelding staat.
2. Controleer of alle bedieningselementen een label hebben, zorg er dus voor dat alle knoppen en invoervelden op je website een label hebben, zodat mensen die gebruik maken van een screenreader weten wat ze doen.
3. Zorg ervoor dat de informatie logisch is geordend, omdat screenreaders de pagina in de volgorde van het DOM(Document Object Model) lezen, moet je ervoor zorgen dat de informatie in de juiste volgorde staat.
4. Maak alle inhoud toegankelijk voor de screenreader, zorg ervoor dat screenreaders toegang hebben tot alle inhoud op je website. Verberg dus geen delen van de site voor screenreaders, tenzij dat echt nodig is. Als je iets wil verbergen, gebruik dan "aria-hidden" om dit aan te geven.

Om te testen hoe de Funda website werkt met een screenreader heb ik VoiceOver gebruikt. Ik heb met de screenreader de website verkend en geluisterd naar hoe de inhoud wordt voorgelezen. Hierbij heb ik gekeken naar hoe afbeeldingen en labels voor bedieningselementen worden beschreven en of de volgorde van de informatie duidelijk is. Over het algemeen was het best duidelijk. Ik kon duidelijk zien welke knoppen er waren en wat hun titels waren.

<img width="565" alt="Schermafbeelding 2023-11-08 om 20 48 54" src="https://github.com/Naddybs/all-human-wcag-audit/assets/144009698/f4508a8d-6729-4d48-acf1-0abe22041c17">
<img width="613" alt="Schermafbeelding 2023-11-08 om 20 47 57" src="https://github.com/Naddybs/all-human-wcag-audit/assets/144009698/4c78e013-c443-438d-8bad-37b259b8e631">

Duidelijk gelabeld 
<img width="948" alt="Schermafbeelding 2023-11-08 om 20 55 14" src="https://github.com/Naddybs/all-human-wcag-audit/assets/144009698/82a833ce-47b1-4c30-907f-1c785096339e">
<img width="1440" alt="Schermafbeelding 2023-11-08 om 20 52 22" src="https://github.com/Naddybs/all-human-wcag-audit/assets/144009698/f63bb36b-8d68-473d-bcb4-44c1948e61ae">


_Tip die ik heb geleerd_

Met de sneltoets "Option + Control + U" kun je een overzicht zien van de koppen, lijsten en andere belangrijke elementen op een webpagina. Dit is een handige functie die je helpt om snel te navigeren naar een specifiek onderdeel van de pagina, vooral als je een screenreader gebruikt. Dit maakt het dus gemakkelijker om naar het deel van de pagina te springen dat je wilt verkennen, zonder dat je alle inhoud één voor één hoeft door te lopen.


<img width="686" alt="Schermafbeelding 2023-11-08 om 20 45 20" src="https://github.com/Naddybs/all-human-wcag-audit/assets/144009698/c6ee75ce-503a-40cc-8901-d62425cb2e2e">

**Het is belangrijk dat de code achter de website ook goed is, zodat de screenreader de informatie correct kan oplezen**

Ik was nog een beetje in de war over de code. Ik was niet zeker of de alt-teksten goed waren gebruikt, ik zag alles groen gemarkeerd toen ik het specifiek opzocht.

alt-teksten opgezocht met de command-F toets, uitkomst niet duidelijk
<img width="1440" alt="Schermafbeelding 2023-11-08 om 19 52 44" src="https://github.com/Naddybs/all-human-wcag-audit/assets/144009698/5c7467fe-0ba7-4ac8-8cf0-b659532e6a82">

Aria labels opgezocht in code

<img width="493" alt="Schermafbeelding 2023-11-08 om 20 59 59" src="https://github.com/Naddybs/all-human-wcag-audit/assets/144009698/dcb37f8e-80bc-49a3-98a2-8d139e3e5d3f">

### Interactive elements test

Op een website wil je dingen kunnen aanklikken, zoals links en knoppen. Maar hoe weet je wat je kunt aanklikken? Daarvoor zijn "aanknopingspunten" belangrijk. Dit zijn visuele hints die vertellen dat iets aanklikbaar is. Bijvoorbeeld, als je een link ziet, is het handig als die link onderstreept is, zodat je weet dat je erop kunt klikken.

Het is ook belangrijk dat als je met je muis over iets beweegt, je ziet dat het aanklikbaar is. Dat noemen we de "hover-state". Maar dit moet niet alleen voor muizen gelden, want mensen gebruiken ook touchscreens. Dus de aanknopingspunten moeten altijd duidelijk zijn, niet alleen als je er met je muis overheen gaat.

<img width="616" alt="Schermafbeelding 2023-11-08 om 22 05 02" src="https://github.com/Naddybs/all-human-wcag-audit/assets/144009698/f15028a6-739c-41e8-a5a9-7ddcfa3967e0">


**Dit helpt iedereen om de website gemakkelijk te gebruiken, ongeacht welk apparaat ze gebruiken. Zo weet je altijd wat je kunt aanklikken op de website.**

**Koppen en Landmark-elementen voor een betere toegankelijkheid**

Koppen en landmark-elementen zijn als wegwijzers op een website. Ze zorgen voor een logische structuur en helpen mensen met hulpmiddelen zoals screenreaders om de pagina gemakkelijker te begrijpen en te navigeren.

**Belangrijke punten:**

1. Koppen (h1-h6) moeten op een logische manier worden gebruikt. Ze geven de hiërarchie van informatie weer. Het is belangrijk dat de visuele stijl van de koppen niet de enige gids is, omdat mensen met visuele beperkingen dit niet kunnen zien. 

2. Landmark-elementen zorgen ervoor dat mensen specifieke delen van de pagina kunnen overslaan. Bijvoorbeeld, het hoofdgedeelte van de pagina (<main>) of het navigatiemenu (<nav>) zijn belangrijke delen. Deze elementen hebben speciale rollen die hulpmiddelen herkennen. Je kunt ook de ARIA-role-attribute gebruiken om aangepaste delen van de pagina aan te duiden, zoals een zoekfunctie.

3. Het is beter om de role="application" te vermijden, tenzij je weet wat je doet. Deze rol schakelt de standaardnavigatie van hulpmiddelen uit, wat verwarrend kan zijn voor gebruikers. Het is belangrijk om te begrijpen hoe role attributen werken voordat je ze gebruikt.


<img width="886" alt="Schermafbeelding 2023-11-08 om 22 02 06" src="https://github.com/Naddybs/all-human-wcag-audit/assets/144009698/176c1d2f-f573-4b04-b883-3809c6475be0">


<img width="902" alt="Schermafbeelding 2023-11-08 om 21 59 15" src="https://github.com/Naddybs/all-human-wcag-audit/assets/144009698/87504531-9fd4-4920-b184-b3cb43c999f0">


Ik heb de toegankelijkheid van de website getest met een screenreader. Met behulp van de sneltoets "Option + Control + U" kon ik snel door de pagina navigeren en controleren of de koppen en landmarks correct waren ingesteld.

Het was duidelijk dat de ontwikkelaars goed werk hebben geleverd. Ik kon gemakkelijk naar specifieke elementen springen, zoals de navigatie, dankzij de landmarks die waren toegevoegd. Bovendien merkte ik dat ze h2-koppen hadden gebruikt om belangrijke subinformatie aan te duiden. Dit maakte het voor mij met gebruik van een screenreader eenvoudig om de inhoud van de pagina te begrijpen en te navigeren.

Al met al was de website goed toegankelijk en gebruiksvriendelijk voor mensen die afhankelijk zijn van hulpmiddelen voor toegankelijkheid. Het correct instellen van koppen en landmarks maakt een groot verschil voor de toegankelijkheid van een website.



