## Onderwerp
Het onderwerp waar ik mijn website over gemaakt heb is overstijgend energie en dan een klein beetje over de energietransitie zijde genomen. Ik heb vooral gekeken naar de algemene dingen zoals: zonneuren in Nederland en hoeveel procent zon-, kern- en windenergie bijdraagt momenteel aan de huidige duurzame energie. Ook zijn er een tweetal 3D-modellen ingevoegd om een beeld te krijgen waar de energie wordt opgewekt.

## Doelgroep
De doelgroep is mensen die wat specifieke informatie willen weten over de energietransitie of geïnteresseerd zijn in energie in het algemeen.

## Designkeuzes
De kleuren die ik hoofdzakelijk op de website gebruikt worden zijn zwart en wit, dit is voor een informatieve en zakelijke website goed en zeer fijn om naar te kijken. De gehele pagina is wit, met hier en daar alleen kleur van de objecten die zijn toegevoegd. Hierdoor wordt je aandacht getrokken naar de content en word je niet afgeleid door de website “zelf”. De navbar is heeft de kleur, gemaakt in RGBA: 0, 0, 0, 0.9. Dit is gedaan zodat de navbar een beetje transparant is, maar niet transparant genoeg dat alle content duidelijk door de navbar heen te zien is.

## Technische aspect
De website heb ik in elkaar gezet met HTML, CSS en Javascript. Dit zijn de “standaard” talen die gebruikt worden bij webontwikkeling. Tevens is er gebruik gemaakt van NodeJS, dit is een Javascript-runtime-omgeving die de gebruiker in staat stelt om JavaScript buiten de browser om te draaien. De site wordt niet geüpload op Github-pages, aangezien er al een website staat op mijn username en er geen mogelijkheid is om twee websites tegelijk online te zetten via Github-pages. In mijn bestanden staat een .gitignore-bestand. Deze is belangrijk om bij site te voegen wanneer er gebruik gemaakt wordt van NodeJS, anders worden alle .cache-files en node-modules mee geüpload, wat de snelheid van de website niet ten goede komt.

Mijn website heb ik geplaatst op: https://atlaswebsite.joranvanduin.nl/ door middel van Netlify. Netlify geeft de mogelijkheid om de dist-folder, die gemaakt is door NodeJS, te uploaden. 

De website heb ik gemaakt met div’s met een procentuele breedte, hierdoor zijn alle elementen van de website even goed uitgelijnd en zal alle content maximaal dezelfde breedte hanteren, wat de leesbaarheid van website weer ten goede komt.

Tevens heb ik, bijna al mijn body scripts, met defer ingeladen, om de snelheid van mijn website te verbeteren. Ik was bang als ik dat niet zou doen, mijn website heel lang zou blijven laden. Ook heb ik de iframes en images lazyloaded, dit zorgt ervoor dat deze iframe pas ingeladen wordt wanneer dit bijna nodig is. Dit komt zowel de snelheid van mijn website als de hoeveelheid benodigde (download)data ten goede.

### OpenLayers
OpenLayers was een zeer lastige viewer om te gebruiken. Voor deze viewer was NodeJS vereist, vandaar dat dit gebruikt is voor de website. Zelfs hierna was het zeer lastig om veel veranderingen aan te brengen in OpenLayers, zelfs met een tutorial en documentatie van OpenLayers zelf en anderen, lukte het mij niet om bijvoorbeeld de basemap aan te passen of een pop-up te genereren. Wel is het mij gelukt om een tweetal WMS-layers, geserveerd via mijn eigen GeoServer, in mijn website te zetten. Ook is het mij gelukt om een geojson in Openlayers te krijgen.

### ChartJS
ChartJS was voor mij een bekende tool. Het maken van deze tool, het toevoegen van data en het plaatsen was een zeer gemakkelijke klus. Bij deze tool heb ik de noorderbreedtes gepakt van de gekozen plaatsen en deze als de horizontale as gebruikt. Voor de verticale as heb ik het aantal zonuren van deze plaats gebruikt. 

### Flourish
Flourish was een vrij gemakkelijke tool om mee te werken. Met de gevonden data van het CBS kon ik heel snel een grafiek in elkaar zetten en toevoegen aan mijn pagina. Wel heb ik lang moeten zoeken naar de juiste visualisatie, maar ik denk dat dit mij uiteindelijk aardig gelukt is. 

### Leaflet
Leaflet was een viewer waar ik al bekend mee was. Echter, liep ik ook tegen problemen aan, mogelijk door het gebruik van NodeJS. Zo wilde mijn geojson niet laden zoals ik gewend was van de vorige keren dat ik met Leaflet gewerkt heb (javascript-file i.p.v. geojson). Dit zorgde ervoor dat ik even moest schakelen met hoe ik de geojson werkend zou krijgen in Leaflet. Uiteindelijk, na wat gepriegel en veel trial and error, was dit mij gelukt en kreeg ik de punten op de kaart. 

### Sketchfab
Sketchfab was een vrij makkelijk tool om mee te werken. Hier moest ik enkel en alleen de modellen uitkiezen welke ik op mijn website wilde hebben en toevoegen. Ik moest er alleen voor zorgen dat de modellen mooi weergegeven werden en dit onderdeel was vrij snel klaar per model die ik toegevoegd heb.

### RawGraphs
RawGraphs was een tool waar ik veel moeite mee had. Ik vond het moeilijk om mijn data goed te bewerken dat ik het resultaat zou krijgen. De data van het CBS was goed, maar moest nog even aangepast worden naar een manier hoe ik dit werkend zou krijgen in RawGraphs. Dit is mij gelukt, nu kwam het tweede probleem: het visualiseren. De data in RawgGraphs visualiseren is niet gemakkelijk, je moet duidelijk weten wat je wil en hoe je dit moet doen, anders is dit een zeer lastig proces om uit te zoeken. Uiteindelijk is mij dit, na veel trial and error, gelukt en kreeg ik resultaten waar ik enigszins tevreden mee was.

### ArcGIS embed
Het toevoegen van ArcGIS embed was een veel makkelijker proces dan RawGraphs, het lastigste was de data te vinden. De data zelf was beschikbaar, het was alleen uitzoeken hoe ik deze data in ArcGIS Online kon krijgen om een embed te verkrijgen. Na enig uitzoekwerk kreeg ik het voor elkaar om de data in ArcGIS Online te krijgen, echter kon ik de kleuren van de WMS-laag niet mee importeren of aanpassen in ArcGIS Online, dit resulteerde helaas in grijze vlakken.

### Datawrapper
Datawrapper was een makkelijke(re) tool om te gebruiken dan RawGraphs. Ik wilde graag dat mijn gebruikte data, voor RawGraphs bij de pagina FossielNL, zichtbaar was in een tabel, zodat dit nog duidelijker af te lezen was. De data in een tabel zetten in Datawrapper en op de website te krijgen was vrij gemakkelijke taak. 

#Mapbox
Mapbox vond ik een ingewikkelde en lastige viewer om te gebruiken en aan te passen. Data had ik snel gevonden op de website van ArcGIS en na wat stappen te hebben ondernomen, o.a. het maken van buffers, middelpunten van de polygonen te hebben bewerkt, kreeg ik geojson, welke nog niet gebruikt kon worden in Mapbox. Deze geojson heb ik omgezet met Mapscaper naar een bruikbaar geojson bestand. Het lukte mij niet om dit lekker werkend te krijgen in het begin. Het toevoegen van een externe geojson was lukte mij dit niet, zelfs met documentatie van Mapbox en het internet lukte mij dit niet. Dit heb ik uiteindelijk opgelost door de geojson in de javascript zelf te zetten, anders kreeg ik helaas geen geojson in mijn website. Wat mij wel redelijk makkelijk lukte was het toevoegen van een uitgebreide pop-up. Ik kreeg snel door hoe ik de pop-up naar eigen wens aan kon passen en hoe ik bijvoorbeeld een foto van de kerncentrale in de pop-up weer kon geven.

## Mijn proces
Het duurde zeer lang voor ik een onderwerp had voor mijn website en zelfs aan het einde was ik nog steeds niet zeker of ik wel dit onderwerp wilde doen. Het werken met HTML, CSS en Javascript was in het begin van het project weer een beetje onwennig, ik moest me weer even verdiepen in verschillende onderdelen om weer exact te weten wat ik moest doen. Dit ging echter vrij snel en hierna was het bouwen van een website vrij gemakkelijk. 

In het begin heb ik mij vooral gefocust op het bouwen van een nette website en de technische aspecten achter deze website. Zo heb ik mijn neef ingeschakeld om mij door het proces van het gebruik en installeren van NodeJS/NPM heen te loodsen. 

Het moeilijkste van het bouwen van de website was dat ik het niet kon vinden met de tools. Ik wist niet hoe ik deze tools toe moest gaan passen in mijn website en vooral wat ik dan in deze tools moest gaan zetten. Na wat voorbeelden van Yolan en de voorbeelden met voorbeeld datasets van enkele tools, wist ik wat ik kon doen en wat ik toe moest voegen aan mijn website. 

Er waren een aantal technische problemen waar ik tegen aanliep, vaak kwam ik hier wel uit met online documentatie, maar soms ook niet. Als dit niet geval was, ging ik aan Yolan vragen of zij tegen hetzelfde probleem aanliep en hoe zij dit dan had opgelost, maar dit gebeurde ook andersom. De meeste problemen kwamen, dachten wij, door het gebruik van NodeJS/NPM. Hierna liep ik zelf nog tegen een aantal problemen aan, waaronder dat inline-style niet wilde werken en NodeJS daardoor crashte. Echter, als NodeJS/NPM niet crasht is de website heel snel en werkt het lekker om met NodeJS/NPM te werken.

