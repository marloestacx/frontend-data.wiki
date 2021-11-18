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
Daarna heb ik een hover effect toegevoegd zodat je kan zien welke cirkel welk nummer is.

```js
    //hover show song titel
    .on("mouseover", function(d) {	
      d3.select(this).transition()
        .duration('50')
        .attr('opacity', '.85');
      div.transition()		
          .duration(200)		
          .style("opacity", .9);		
      div.html(d.target.__data__.name)	
          .style("left", (d.pageX) + "px")		
          .style("top", (d.pageY - 28) + "px");	
      })					
    .on("mouseout", function(d) {	
      d3.select(this).transition()
        .duration('50')
        .attr('opacity', '1');
          
        div.transition()		
            .duration(500)		
            .style("opacity", 0);	
  });

```

Toch kreeg ik nog vaak een error met het ophalen van de data, hierdoor heb ik ervoor gekozen om een count te gebruken om te zien of hij bij het laatste element in de array is. array.at werd bovendien ook helemaal niet ondersteund op Safari dus daar deed deze het al helemaal niet.

```js
if(count == array.length - 1){
            circlePack(songData);
          }
          count++

```

## Samenvatting

### Wat heb ik vandaag gedaan?

Kleur toegevoegd, hover effect toegevoeg en data ophalen aangepast

### Wat ga ik morgen doen?

Een filter functie toevoegen