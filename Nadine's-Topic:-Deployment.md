## Deployment
Deployment is kort gezegd: een applicatie beschikbaar maken voor de eindgebruiker. De applicatie wordt op een webserver geplaatst zodat deze vie het internet kan worden gebruikt. Er zijn meerdere platforms waarop je je applicatie kan deployen. Ik heb onderzoek gedaan naar Netifly, Glitch en Heroku. 

## Netifly
Bij Netlify kwam ik er al snel achter dat je daar geen Node.js op kan deployen, maar alleen frameworks en statische bestanden net als bij GitHub. Deze optie viel daarom al snel af.

## Glitch
Bij glitch is het mogelijk om je Github repo te clonen en deze te deployen. Je klikt op "clone from git repo" en je vult de URL van je repository hier in. Vanuit hier kom je in een soort van online code editor, wat erg handig kan zijn als je af en toe wat kleine dingen wilt aanpassen. Nu moet je zorgen dat je .env file erin komt zodat er wel toegang is tot deze bestanden. Je ziet er vanzelf een slotje voor verschijnen, wat betekend dat dit een beveiligd bestand is.
Glitch is een gebruiksvriendelijke website om je app op te deployen. Helaas moet je de bestanden telkens met de hand aanpassen of telkens de git repository opnieuw clonen. Wanneer je dus ondertussen nog aan je app wilt werken, is dit niet de meest geschikte website om te gebruiken.

## Heroku
Heroku heeft zijn eigen CLI, wat inhoud dat je via de terminal je app kan deployen. Om te beginnen moeten we deze CLI installeren. Dat doen we met de volgende command:
```brew tap heroku/brew && brew install heroku```
wanneer je hierna ```heroku``` typt in de terminal, kan je zien of het goed is geinstalleerd.
Vervolgens kan je typen ```heroku login``` Vanuit hier word je doorgestuurd naar een login pagina in de browser. Wanneer je bent ingelogd kan je weer terug gaan naar de terminal waar je vervolgens ziet dat je bent ingelogd.
Nu kan je naar je dashboard.heroku.com gaan en een nieuwe app maken door op 'new' > 'create new app' te klikken.
Er wordt nu gevraagd hoe je applicatie heet en er wordt gekeken of deze naam nog beschikbaar is. Hierna wordt de app aangemaakt.
Je komt nu op een pagina waar in stappen staat beschreven hoe je je applicatie kan deployen. Het inloggen bij heroku en het initialiseren van mijn git repository had ik al gedaan, dus die stappen kon ik overslaan.
Wat ik nog wel moet doen is heroku toevoegen als een remote, zodat ik mijn bestanden naar heroku kan pushen. Dit doe ik met de onderstaande command:
```heroku git:remote -a datingapp-novel-love```

Wanneer je nog dingen hebt aangepast moet je de volgende commands nog even uitvoeren: 
```git add .```
```git commit -am "make it better"```

Om je app nu te deployen moeten we alle files naar heroku pushen.
```git push heroku master```

### port
Ook moet er nog wat veranderd worden aan je code. De poort stond bij ons namelijk om 8000, maar door heroku wordt er zelf een code gegenereerd.
```
const port = process.env.PORT;
app.listen(port || 8000, () => {
    console.log("Your app is now running on http://localhost:8000");
});
```
Op deze manier wordt er gekeken of er een port beschikbaar is en anders wordt de server gewoon gedraaid op de localhost:8000.

### procfile
Ook moest ik nog een bestand genaamd 'procfile' aanmaken. Heroku heeft deze file nodig om te weten welk bestand hij moet lezen om de app te starten. In mijn procfile heb ik de volgende regel gezet:
```web: node src/index.js```
Deze regel is nodig om de node.js applicatie te kunnen starten

### Heroku config
Als aller laatste moest ik mijn env variabelen nog doorgeven aan heroku. Dat doe je op de volgende manier:
```heroku config:set <variable>```
Ipv <variabele> zet je bijvoorbeeld ```DB_PASS=myPassword1```
Op deze manier vul je alle env variabele in.

### Online
Zorg goed dat alle veranderingen zijn gepusht naar heroku en open de link die is weergegeven in de terminal. Bij ons is dit:
https://datingapp-novel-love.herokuapp.com/

### Reflectie
Ik vond het erg leerzaam om te leren hoe je een applicatie kan deployen. Op het begin kreeg ik veel errors, maar ik heb geleerd hoe ik deze kon oplossen. Ook is het natuurlijk gewoon erg leuk om je applicatie echt online te hebben staan, zodat je hem gemakkelijk aan andere mensen kan laten zien

## Bronnen
* 3.5 Web Application Deployment (Glitch and Heroku) - Working with Data and APIs in JavaScript. (2019, 19 juni). [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=Rz886HkV1j4

* A. (2020, 15 januari). Deploying node js application in netlify. Geraadpleegd op 19 juni 2020, van https://community.netlify.com/t/deploying-node-js-application-in-netlify/7378

* Getting Started on Heroku | Heroku Dev Center. (z.d.). Geraadpleegd op 19 juni 2020, van https://devcenter.heroku.com/start

* Glitch: The friendly community where everyone builds the web. (z.d.). Geraadpleegd op 19 juni 2020, van https://glitch.com/

* The Procfile | Heroku Dev Center. (z.d.). Geraadpleegd op 19 juni 2020, van https://devcenter.heroku.com/articles/procfile
