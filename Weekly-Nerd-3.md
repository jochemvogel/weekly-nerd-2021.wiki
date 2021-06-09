## Article

[How To Cache Dynamic Pages On Demand With A Service Worker In SvelteKit](https://jochemvogel.medium.com/how-to-cache-dynamic-pages-on-demand-with-a-service-worker-in-sveltekit-4b4a7652583d)

Krijg ik hier extra punten voor 😂

Ze willen dat ik 'm repost op https://medium.com/geekculture of https://javascript.plainenglish.io/

![Requests](https://i.ibb.co/8gQc0Zv/Screenshot-2021-06-09-at-15-00-39.png)

## Question

In de verschillende vakken die je hebt gevolgd zijn technieken en werkwijzen aan bod gekomen die een "echte" frontender ook doet: prototypen, experimenteren, ingewikkelde code, simpele code, onderzoeken, testen, lezen, documenteren, en heel veel HTML, CSS en JS, op de client en op de server. Welke onderwerpen hebben de meeste indruk op je gemaakt? Een gastspreker of een test? Een inzicht tijdens een Discord-sessie met een van de student-assistenten? Schrijf per vak wat je hebt geleerd en wat je meeneemt als frontender.

### Antwoord

### CSSttr
Hier heb ik heel veel over CSS geleerd. Hiervoor was ik echt een 'class persoon' die lekker met BEM en Sass werkt. Ik ben niet van mening veranderd, omdat dit nog steeds goed werkt. Maar op het moment dat je geen Sass gebruikt, dan is het gebruik van selectoren eigenlijk een heel goed idee. Hiervoor had ik echt een idee wat nou `>` `~` `+` of `.` deed. Als ik ze een keer nodig had, deed ik ze gewoon een voor een tot ik de goede had.

### WAFS
Tijdens dit vak kwam ik ook eigenlijk een beetje tot het inzicht 'hoe het allemaal werkt'. Ik wist het allemaal wel een beetje, maar toch weer niet. Zie het als: ik had de puzzelstukjes wel, maar de puzzel had ik nog niet af. Bij dit vak was dat uiteindelijk wel het geval.

Ik kwam erachter dat je met Node verbinding kan maken met een database en vervolgens daar weer een API (REST of GraphQL) van kan maken. Deze fetch je weer in de front-end en zo combineer je een back-end met een front-end.

Daarnaast was het ook allemaal weer even wennen in het begin. Ik had daarvoor al best veel gedaan met Vue & React en om dan in Vanilla dingen te gaan doen, was echt wennen. Eerlijk gezegd wist ik niet eens dat al deze dingen ook in Vanilla konden, terwijl dat natuurlijk hartstikke raar is. Frameworks zijn bovenop Vanilla gemaakt, dus natuurlijk kan het.

Misschien hoorde het niet helemaal bij het vak, maar ik heb ook veel geleerd op het gebied van documentatie. Ik vond het erg leuk om mijzelf hierin de verdiepen (README). Daar heb ik de rest van de vakken ook profijt van gehad.

### PWA
Bij het van Progressive Web Apps heb ik toch wel het meeste geleerd over Node. Hiervoor had ik er (m.u.v. WAFS) niet echt mee gewerkt. Tijdens het vak heb ik mij hier enorm in verdiept en eigenlijk had ik continu te weinig tijd. Service Workers is ook weer iets wat ik geleerd heb, maar natuurlijk ook de build scripts.

Ook heb ik veel geleerd over folder structure. Ik heb mij verdiept in MVC en dit direct toegepast. Ik ben echt het hele vaak bezig geweest met nieuwe dingen. Dat maakte het soms wel frustrerend, omdat het leek alsof er steeds meer bij kwam kijken. Ik heb overal wat van opgepikt en de rest heb ik ergens in een lange Trello lijst gezet. Hier kijk ik later nog naar (of niet).

### BT
Hier heb ik veel geleerd over Progressive Enhancement. Ik had er hiervoor nog nooit over gehoord. Ik begreep ik niet waarom zouden mensen JavaScript uitzetten bijvoorbeeld? Progressive Enhancement is als het ware een mindset die je moet hebben. Het is heel verleidelijk om hele fancy apps te maken met veel animaties. Alleen zorg er eerst maar eens voor dat iedereen überhaupt de site kan zien. Dan kun je daarna wel nieuwe dingen toevoegen.

Daarnaast heb ik geleerd dat je echt moet testen in verschillende browsers. Ik had bijvoorbeeld een `datetime-local` gebruikt, maar Firefox ondersteund dat helemaal niet. De oude browser die ik testte ondersteunde nog niet eens `time`, waardoor ik het uiteindelijk op heb gelost door met een `input text`. Dit had ik dus echt niet geweten als ik niet had getest.

Het meeste dat mij bijgebleven is, is echt het stuk over de mindset die je moet hebben. Eerst semantische HTML. Dan dat stylen met CSS en dan pas JavaScript. In het verleden gebruikte ik nog wel eens een `h3` waar eigenlijk een `h2` hoorde. Dat deed ik puur voor styling redenen. Dat doe ik dus nu nooit meer.

### HCD
Dit was denk ik wel het vaak waar ik (indirect) het meeste geleerd heb. Niet echt praktisch kennis (zoals designen en developen), maar meer een de manier van denken. Het testen met Roger was echt heel bizar. Ik had nooit verwacht dat iemand zo veel moeite zou hebben met het internet.

Door dit vak ga ik er in de toekomst echt rekening mee houden. Eerlijk gezegd word ik geen accessibility expert, maar het testen is enorm belangrijk. Een WCAG lijstje afgaan: heel leuk, maar hoe ervaart iemand jouw applicatie nou echt?

### RTW
Misschien vond ik achteraf gezien dit wel het leukste vak. Dit kwam eigenlijk, omdat ik hier veel van de vorige vakken kon toepassen. Het ging uiteindelijk om het real time aspect en ik heb zeker op het gebied van sockets wat geleerd. Maar naast de sockets heb ik ook weer veel met Node gedaan. Ook ben ik weer aan de slag gegaan met client-side JavaScript en dat vond ik ook weer leuk.

Ten slotte heb ik Firebase gebruikt als data management. Twijfelde nog tussen MongoDB en Firebase. MongoDB omdat het mij wel tof leek om te doen. Uiteindelijk was Firebase (in mijn optiek) toch wat praktischer.

## Notes

### Mirabeau
- Dave (Front-end) & Alex (Designer) gaven de talk(s)
- Mirabeau is onderdeel van Cognizant (wereldwijd bedrijf)
- Het ging onder andere over T-Shaped front-end developers. T-Shaped 'professionals' zijn mensen die zowel specialistisch, als brede kennis hebben. Dus op het gebied van front-end: Zijn goed in front-end, maar hebben ook kennis van design bijvoorbeeld.
- Bij Mirabeau zitten de front-end developers dichter bij de designers, dan de developers (let op: dit is natuurlijk niet overal zo). 
- Dave gaf aan dat er niets mis is met SPA frameworks, zo lang er maar SSG/SSR toegepast kan worden. Dit heeft weer te maken met PE. Op het moment dat iemand (voor welke reden dan ook) geen JS aan heeft staan, moet de app het nog wel doen. Niet dat er opeens staat `Please enable JavaScript to use this app.`
- Pas ook op met frameworks. Ze helpen heel erg, maar zorg dat je de basis begrijpt en nooit bijvoorbeeld een 'React developer' wordt.