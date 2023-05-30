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




