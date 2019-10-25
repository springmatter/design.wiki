```html
<SmButton
  kind="primary"
  icon="plus" 
  @click="handleClick"
  small
>
  Add New
</SmButton>
```
| Prop | Required | Type | Valid | Description |
| ---- | ---------| ---- | ----- | ----------- |
| `kind` | no | String | `primary` `secondary` `alternate` | Determines the visual style of the button |
| `icon` | no | String | An exact icon name from [Feather Icons](https://feathericons.com/) | Adds a properly positioned icon inside the button |
| `small` | no | Boolean | -- | Makes the button smaller |

`SmButton` is a thin wrapper around standard HTML buttons. Any standard HTML button attributes can be used on `SmButton`. It emits one event called `click` on click.

If no kind is specified `SmButton` acts as a simple clickable wrapper. If you have a clickable item on your page that is not a link, we highly recommend you wrap it inside a button. This makes it easier for screen readers to determine that the element is clickable, and also automatically provides a focus outline.

Here's what the buttons look like:
![buttons](https://user-images.githubusercontent.com/4454291/67585190-0fa38e00-f71d-11e9-9c14-60f2c2a06096.jpg)
