```html 
<Heatmap
   :geojsonLocations="['files/buckthorn.geojson', 'files/loosestrife.geojson]"
   jpgLocation="files/small.jpg"
   :northBound="42.6501222222"
   :eastBound="-82.5265527778"
   :southBound="42.6470916667"
   :westBound="-82.5306694444"
/>
```

| Prop | Required | Type | Valid | Description |
| ---- | ---------| ---- | ----- | ----------- |
| `geojsonLocations` | yes | List of strings | Files should be located in the `public/files` folder of your Vue app | Locations where ARGOS network prediction geojson files can be located |
