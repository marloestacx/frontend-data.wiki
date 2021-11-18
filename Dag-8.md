Vandaag heb ik de filter functie werken gekregen, het ging fout doordat er geen key in de array zat waardoor d3 niet wist welke cirkel er geüpdate moest worden. Dit kon heel simpel door hem te definiëren bij het aanmaken van de cirkel 

```js
    const circle = g.selectAll('circle').data(songData, function(d) { return d.name; });
```

Daarna heb ik een legenda toegevoegd, het mooiste was geweest als ik deze had gemaakt met de data uit de array maar helaas was daar geen tijd voor, hierdoor heb ik nu de data er handmatig ingezet.

```js
function legend(){
//Legend
//Albums
svg.append("text").attr("x", 10).attr("y", 40).text("Album").style("font-size", "19px").attr("alignment-baseline","middle")
svg.append("circle").attr("cx",10).attr("cy",70).attr("r", 6).style("fill", "grey")
svg.append("circle").attr("cx",10).attr("cy",100).attr("r", 6).style("fill", "black")
svg.append("circle").attr("cx",10).attr("cy",130).attr("r", 6).style("fill", "green")
svg.append("circle").attr("cx",10).attr("cy",160).attr("r", 6).style("fill", "blue")
svg.append("circle").attr("cx",10).attr("cy",190).attr("r", 6).style("fill", "pink")
svg.append("circle").attr("cx",10).attr("cy",220).attr("r", 6).style("fill", "#FF0000")
svg.append("circle").attr("cx",10).attr("cy",250).attr("r", 6).style("fill", "yellow")
svg.append("circle").attr("cx",10).attr("cy",280).attr("r", 6).style("fill", "white").style("stroke", "black")
svg.append("text").attr("x", 30).attr("y", 70).text("folklore").style("font-size", "15px").attr("alignment-baseline","middle")
svg.append("text").attr("x", 30).attr("y", 100).text("Reputation").style("font-size", "15px").attr("alignment-baseline","middle")
svg.append("text").attr("x", 30).attr("y", 130).text("evermore").style("font-size", "15px").attr("alignment-baseline","middle")
svg.append("text").attr("x", 30).attr("y", 160).text("1989").style("font-size", "15px").attr("alignment-baseline","middle")
svg.append("text").attr("x", 30).attr("y", 190).text("Lover").style("font-size", "15px").attr("alignment-baseline","middle")
svg.append("text").attr("x", 30).attr("y", 220).text("Red").style("font-size", "15px").attr("alignment-baseline","middle")
svg.append("text").attr("x", 30).attr("y", 250).text("Fearless").style("font-size", "15px").attr("alignment-baseline","middle")
svg.append("text").attr("x", 30).attr("y", 280).text("Other").style("font-size", "15px").attr("alignment-baseline","middle")


//Populairity
svg.append("text").attr("x", 10).attr("y", 330).text("Popularity").style("font-size", "19px").attr("alignment-baseline","middle")

// The scale you use for bubble size
var size = d3.scaleSqrt()
  .domain([1, 100])
  .range([1, 100]) 

// Add legend: circles
var valuesToShow = [{name: 'Least popular', number: 10}, {name: 'Average', number: 50},{name: 'Most popular', number: 100}]
var xCircle = 110
var xLabel = 250
var yCircle = 550

svg
  .selectAll("legend")
  .data(valuesToShow)
  .enter()
  .append("circle")
    .attr("cx", xCircle)
    .attr("cy", function(d){ return yCircle - size(d.number) } )
    .attr("r", function(d){ return size(d.number) })
    .style("fill", "none")
    .attr("stroke", "black")

    console.log(songData)

// Add legend: segments
svg
.selectAll("legend")
.data(valuesToShow)
.enter()
.append("line")
  .attr('x1', function(d){ return xCircle + size(d.number) } )
  .attr('x2', xLabel)
  .attr('y1', function(d){ return yCircle - size(d.number) } )
  .attr('y2', function(d){ return yCircle - size(d.number) } )
  .attr('stroke', 'black')
  .style('stroke-dasharray', ('2,2'))

// Add legend: labels
svg
.selectAll("legend")
.data(valuesToShow)
.enter()
.append("text")
  .attr('x', xLabel)
  .attr('y', function(d){ return yCircle - size(d.number)} )
  .text( function(d){ return d.name } )
  .style("font-size", 15)
  .attr('alignment-baseline', 'middle')
}  
```

## Samenvatting

### Wat heb ik vandaag gedaan?

De filter werkend gekregen en een legenda gemaakt

### Wat ga ik morgen doen?

Wat styling en mijn wiki afmaken