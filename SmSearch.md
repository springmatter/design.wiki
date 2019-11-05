```html
  <SmSearch
    :targets="[{'scientific_name':'frangula alnus', 'common_name': 'glossy buckthorn'}, 
               {'scientific_name':'lythrum salicaria', 'common_name': 'purple loostrife'}, 
               {'scientific_name': 'alliaria petiolata', 'common_name': 'garlic mustard'}]"
    @searched="someFunction" 
/>
```
| Prop | Required | Type | Valid | Description |
| ---- | -------- | ---- | ----- | ----------- |
| `targets` | yes | List of Strings or List of Dictionaries| A list of a consistent type, of any strings or any dictionaries where all dictionaries have the same keys | A list of elements to be searched |


`SmSearch` provides [Fuse.js](https://fusejs.io) search functionality over a list of strings or a list of dictionaries, returning the same type as provided. The component defines the following `options` to be used with the Fuse instance. 

```html
options: function() {
      let keys = (typeof this.targets[0] == "string") ? [] : Object.keys(this.targets[0]);
      return {
        shouldSort: true,
        threshold: 0.3,
        location: 0,
        distance: 100,
        maxPatternLength: 32,
        minMatchCharLength: 1,
        keys: keys
      };
```

If a list of dictionaries is provided, the Fuse instance will search over all keys in each dictionary, assuming that each dictionary has the same keys. For a detailed explanation of other options, visit [https://fusejs.io](https://fusejs.io).

Furthermore, `SmSearch` emits a `searched` event, where the list of search results will be passed as an argument to `someFunction`.


![search](https://user-images.githubusercontent.com/26697716/68226526-38027680-ffc0-11e9-980d-634503ec4728.png)
