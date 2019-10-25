```html
<SmIcon name="map" size="s" />
```

| Prop | Required | Type | Valid | Description |
| ---- | ---------| ---- | ----- | ----------- |
| `name` | no | String | Exact name of an icon from [Feather Icons](https://feathericons.com) | Determines the icon to be displayed |
| `size` | no | String | `s` `m` `l` | Determines the size of the icon |

`SmIcon` uses the open source icon set [Feather Icons](https://feathericons.com) in the background. Their website contains a full list of icons and their names for reference. The icons get put in as inline svg, which means we are still able to alter their stroke color if we desire. This is useful for making red warning icons for example.

They come in three sizes but default to medium, which should cover most use cases.

Here is a subset of the icons provided by Feather:

<img width="762" alt="Screen Shot 2019-10-25 at 12 24 18 PM" src="https://user-images.githubusercontent.com/4454291/67587675-5fd11f00-f722-11e9-901a-094bd0509a3d.png">
