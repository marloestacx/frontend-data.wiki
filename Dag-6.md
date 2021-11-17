Vandaag heb ik toegevoegd dat de kleur van de cirkel veranderen per album naam. Hierdoor krijg je te zien bij welk album welke nummers horen.

```js
    .attr("fill", function(songData) {
      if (songData.album == "folklore") {
        return "grey";
      } 
      if (songData.album == "evermore") {
        return "green";
      } 
      else if (songData.album == "reputation") {
        return "black";
      }
      else if (songData.album.includes("1989")) {
        return "blue";
      }
      else if (songData.album.includes("Red")) {
        return "#FF0000";
      }
      else if (songData.album.includes("Lover")) {
        return "pink";
      }
      else if (songData.album.includes("Fearless")) {
        return "yellow";
      }
      return "white";
    })
```