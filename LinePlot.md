```html
<LinePlot
   dateTime
   :xValues="['2010-06-01', '2010-09-02', '2012-06-03', '2012-12-04', '2013-01-05', '2013-06-05', '2014-06-05']"
   :yValues="[['1.1', '1.2', '1.0', '0.9', '0.85', '0.75', '0.7'],
              ['0.2','0.3', '0.4', '0.8', '0.9','0.9', '0.95']]"
   :yLabels="['First', 'Second']"
   dualAxis
/>
```
| Prop | Required | Type | Valid | Description |
| ---- | ---------| ---- | ----- | ----------- |
| `dateTime` | no | Boolean | -- | Determines whether a date-time should be parsed from the string |
| `xValues` | yes | Array | any numbers or [date-times](https://www.w3schools.com/js/js_date_formats.asp)  | An array of 'x' values, ordered such that a line will connect consecutive values |
| `yValues` | yes | Array of Arrays | any numbers | This array can hold any number of arrays where each will define a line when paired with the xValues, requiring that each array matches the xValues array in length |
| `yLabels` | yes | String | any strings | Identifies labels for each yValues array in the same indexed order |
| `dualAxis` | no | Boolean | -- | Flag for creating two 'y' axes |

The dualAxis flag has limited functionality, requiring that there are only two lines defined. LinePlot also includes functionality for tooltips upon hover, and line isolation when hovering over the labels. 

The following image is a screenshot for the code sample above. 
![LinePlot Example](https://user-images.githubusercontent.com/26697716/67722087-a5a21780-f9ae-11e9-90e7-b690dfe0a185.png)