In deze sprint hebben wij veel geleerd over realtime, met het werken van socket.io en hoe je dit moet implementeren.

De feedback die wij de vorige keer hebben gekregen zijn de volgende dingen:

- Card van spelers veranderen in een kolom onder elkaar
- Wanneer er meerdere bijv: assist zijn dit met cijfertjes doen inplaats meer bullets (op dit moment)
- Contrast score verbeteren + checken
- Live score kunnen toevoegen

Van deze punten hebben wij issues gemaakt en deze in het projectboard gezet.


***

## Player Card

Het eerste waar wij mee begonnen zijn is de speles cards aan te passen, dit was redelijk snel gedaan. Sander heeft gezorgd voor een ontwerp en Tim heeft uiteindelijk de nieuwe card gemaakt met de juiste css:

Nieuwe:  
```css
.card-player {
  position: relative;
  display: flex;
  justify-content: space-around;
  align-items: center;
  background-color: var(--c-player-cards);
  border-radius: var(--br-card);
  width: 90%;
  height: 25px;
  margin: 0.3rem;
}
```
Oude:
```css
.card-player {
  position: relative;
  display: flex;
  justify-content: space-around;
  align-items: center;
  background-color: var(--c-player-cards);
  border-radius: var(--br-card);
  width: 115px;
  height: 50px;
  margin: 0.5rem;
}
```

Het was een snelle oplossing maar wel met een groot effect, omdat het er nu anders uit ziet.


***

## Bullets counting

De volgende issue was om bij spelers die meerdere goals, assists etc hadden die op te laten lopen met cijfertjes inplaats van meer bullets. Dit is uiteindelijk gelukt met de length property. Dit is op deze manier opgebouwd:

```js 
 <% let goals =  data2.scoredPoints.filter(stats => stats.scoredBy === players.playerId).length %>
 <% if (goals > 0) { %>
   <div class="score-bullet"> <%- goals %></div>
 <% } else { %>
   <div class="score-bullet-no"></div>
 <% } %>
```

***

## Socket

Om socket te installeren heb ik `npm install socket.io` gedaan, hierdoor wordt dit toegevoegd aan de pakkage json. Ook in de head van html heb ik socket toegevoegd om client-side socket te gebruiken.

```html
 <script src="/socket.io/socket.io.js"></script>
```

Ik (Tim) heb een form aangemaakt om de score in te vullen:

```html
      <form id="scoreForm">
        <legend>
          <input type="number"  min="0" max="1" name="hometeam" placeholder="hometeam" autocomplete="off" >
        </legend>
        <legend>
          <input type="number"  min="0" max="1" name="pretendteam" placeholder="pretendteam" autocomplete="off" >
        </legend>
        <input type="submit" name="" id="" autocomplete="off">
      </form>
```

Ik zorg met client-side javascript dat de nieuwe score zichtbaar is op de website:

```js 
form.addEventListener("submit", function (event) {
  event.preventDefault(); // Prevent form submission from reloading the page

  const homeScore = document.querySelector('input[name="hometeam"]').value;
  const awayScore = document.querySelector('input[name="pretendteam"]').value;

  console.log(homeScore);

  // Send the updated scores to the server via Socket.IO
  socket.emit("updateScore", { homeScore, awayScore });
});

socket.on("scoreUpdated", function (data) {
  const homeScoreDisplay = document.getElementById("homeScoreDisplay");
  const awayScoreDisplay = document.getElementById("awayScoreDisplay");

  // Update the score display elements
  homeScoreDisplay.textContent = data.homeScore;
  awayScoreDisplay.textContent = data.awayScore;
});
```

En daarbij heb ik server side javascript voor het updaten naar alle clients:

```js 
ioServer.on("connection", (client) => {
  console.log(`user ${client.id} connected`);
  
  client.on("disconnect", () => {
    console.log("User disconnected");
  });
  
  client.on("updateScore", function (data) {
    // Update the scores here
    const homeScoreChange = parseInt(data.homeScore);
    const awayScoreChange = parseInt(data.awayScore);
    let homeScore = 0;
    let awayScore = 0;

    homeScore += homeScoreChange;
    awayScore += awayScoreChange;

    // Broadcast the updated scores to all connected clients
    client.emit("scoreUpdated", { homeScore, awayScore });
  });
});
```

