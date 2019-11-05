```html
  <SmSearch
    :targets="[{'scientific_name':'frangula alnus', 'common_name': 'glossy buckthorn'}, 
               {'scientific_name':'lythrum salicaria', 'common_name': 'purple loostrife'}, 
               {'scientific_name': 'alliaria petiolata', 'common_name': 'garlic mustard'}]"
    @searched="someFunction" />
```
| Prop | Required | Type | Valid | Description |
| ---- | -------- | ---- | ----- | ----------- |
| `targets` | yes | List of Strings or List of Dictionaries| -- | A list of searchable elements |


`SmDropdown` is a simple component to be used for selecting an element from a list. A max-height is set to display five elements, with overflow set to scroll. Additionally, the selected element can be accessed outside the component using `v-model` and any variable name. Add a css class to the component to apply a desired width. 

Here are some dropdown examples and use states: 
![dropdowns](https://user-images.githubusercontent.com/26697716/68223429-c4aa3600-ffba-11e9-85e0-41c26b3c2d88.png)
