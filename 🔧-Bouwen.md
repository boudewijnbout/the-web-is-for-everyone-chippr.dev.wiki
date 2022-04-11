Ik begon met de bouwfase door de GitHub repository vanuit school te forken en een basic node applicatie op te zetten. Vervolgens heb ik een homepagina gecreëerd, hiervoor heb ik de HTML en CSS van de vorige Chippr opdrachten gebruikt, omdat dit veel tijd scheelde. Hierna heb ik mij gefocust op het maken van de NodeJS back-end. Ik begon met het terugsturen van een HTML pagina als er een bepaalde route werd aangevraagd. Zo laad ik de overzichtspagina op als de `"/"` url word ingetoetst in de browser. Vervolgens heb ik deze pagina dynamisch gemaakt door data naar de pagina te sturen via de NodeJS back-end. 

Vervolgens ben ik gaan werken aan de detailpagina van een project. Deze moet getoond worden als op de overzichtspagina één specifiek project word aangeklikt. Hiervoor moest ik de data tonen die hoort bij het aangeklikte project. Dit bleek uiteindelijk veel lastiger dan ik dacht. Toen ik eenmaal de data voor de detailpagina had moest ik deze alleen nog wat styling geven en toen was de detailpagina ook klaar.

## Code conventies

Ik maakte gebruik van een aantal basis principes voor het schrijven van comments, deze zijn als volgt:

### HTML

In HTML maakte ik gebruik van de volgende comment: `<!-- Comment Naam -->`. Deze comment gebruiken wij voor elke section, wrapper en ieder ander element, hierdoor ontstaat er in onze optiek beter leesbare code en is de structuur van het bestand duidelijker.

### CSS

In CSS maakte ik gebruik van de volgende comments: 

<img src="https://github.com/boudewijnbout/saml-zelftestapp-campaign-website-flow/blob/main/assets/images/screenshot-big-comment-css.png">

Bovenstaande comment methode gebruikte ik om grote gedeeltes zoals een header of een nieuwe section af te bakenen in mijn CSS bestand. Ik vind dit persoonlijk erg fijn werken, omdat bij het scrollen door het CSS bestand je oog heel erg wordt getrokken door de grote comments, daarnaast kan je met het zoeken in het CSS bestand ook makkelijker vinden wat je zoekt door het grote comment blok.

Ik gebruikte in CSS ook de enkele regel comment: `/* Comment Naam */`. Deze gebruikte ik in dit project voor het aangeven van kleine dingen, zoals een child van een parent in CSS of voor een ander klein element wat geen groot comment block nodig heeft.