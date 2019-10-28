```html
 <LinePlot
   xType="date"
   :xValues="['2010-06-01', '2010-09-02', '2012-06-03', '2012-12-04', '2013-01-05', '2013-06-05', '2014-06-05']"
   :yValues="[['1.1', '1.2', '1.0', '0.9', '0.85', '0.75', '0.7'],
              ['0.2','0.3', '0.4', '0.8', '0.9','0.9', '0.95']]"
   :yLabels="['First', 'Second']"
   dualAxis
/>
```
| Prop | Required | Type | Valid | Description |
| ---- | ---------| ---- | ----- | ----------- |
| `xType` | yes | String | `date` `number` | Determines whether a date-time should be parsed from the string|
| `xValues` | yes | Array | Any number or [javascript date-time format] (https://www.w3schools.com/js/js_date_formats.asp)  | An array of 'x' values to associate with each array in yValues |