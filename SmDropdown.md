```html
<SmDropdown
  v-model="selection"
  :targets="['frangula alnus','lythrum salicaria', 'alliaria petiolata']"
  searchable />
```
| Prop | Required | Type | Valid | Description |
| ---- | -------- | ---- | ----- | ----------- |
| `targets` | yes | List of Strings | -- | A list of selectable elements |
| `searchable` | no | Boolean | -- | Adds `SmSearch` functionality over the list of targets |


`SmDropdown` is a simple component to be used for selecting an element from a list. A max-height is set to display five elements, with overflow set to scroll. Additionally, the selected element can be accessed outside the component using `v-model` and any variable name. Add a css class to the component to apply a desired width. 

Here are some dropdown examples and use states: 
![dropdowns](https://user-images.githubusercontent.com/26697716/68223103-28802f00-ffba-11e9-9fba-52272f2a136f.png)
