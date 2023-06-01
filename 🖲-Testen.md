## Sportdag

Op dinsdag 30 mei ben ik (Tim) bij de sportdag geweest, koop gaf een lesje frisbee. Ook een perfecte kans om onze applicatie te testen voor UltiTv, helaas kwam ik tot de conclusie dat ik een error kreeg als ik de score wou in vullen:

```js
ReferenceError: homeScore is not defined
```

Eigenlijk best zonde maar wel goed dat ik er nu achter kom dan op een later moment, blijkbaar had ik per ongeluk tijdens het coderen de variabelen weg gehaald zonder te weten dat deze heel belangrijk waren.

```js
    let homeScore = 0;
    let awayScore = 0;
```

Deze zaten niet meer in de index.js en daardoor kreeg ik de error. Het is zonde dat ik het niet kon testen maar ik heb er wel van geleerd dat ik vaker een test moet doen voordat je denkt dat het goed is. Gelukkig heb ik de error gevonden en is het opgelost.

> ![MicrosoftTeams-image](https://github.com/SanHont/connecting-people-realtime-web-app/assets/62908209/2c9900d6-bb16-47ee-b71d-626b60815faa)

