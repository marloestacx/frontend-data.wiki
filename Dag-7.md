Vandaag ben ik bezig geweest met de filter functie, deze werkt bijna alleen als je filtert word deze niet goed geüpdate. Hij haalt nu de laatste 9 cirkels weg en zet de verkeerde titel bij de verkeerde cirkel 

```js
//filter
d3.select('#filter').on('change', function() {
  // This will be triggered when the user selects or unselects the checkbox
  const checked = d3.select(this).property('checked');
  if (checked === true) {
    // Checkbox was just checked
    // Keep only data with artist Taylor Swift
    const filtered_data = songData.filter((d) => d.artist === 'Taylor Swift');
    circlePack(filtered_data);  // Update the chart with the filtered data
  } else {
    // Checkbox was just unchecked
    circlePack(songData);  // Update the chart with all the data we have
  }
});  
```

## Samenvatting

### Wat heb ik vandaag gedaan?

Bezig geweest met de filter functie

### Wat ga ik morgen doen?

Verder met de filter functie en een legenda toevoegen