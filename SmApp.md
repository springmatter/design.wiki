```html
<SmApp :links="links" :logoSrc="logoSrc" />
```
| Prop | Required | Type | Valid | Description |
| ---- | ---------| ---- | ----- | ----------- |
| `logoSrc` | no | String | Well formed path to image or svg | Path to your app's logo. Will appear in the top left of the nav bar |
| `links` | no | Array | `[ { icon: <feather-icon-name>, path: "/path" } ]` | Array of objects containing the route path and the exact name of an icon from [Feather Icons](https://feathericons.com). SmApp will use these to form the nav |
| `noSettings` | no | Boolean | -- | Disables the settings link in the nav bar |

`SmApp` provides the initial structure for the whole app. It comes with a nav bar out of the box, and all you need to do is fill it with links via the `links` prop. Under the hood it is a nav bar with instances of [`<router-link>`](https://router.vuejs.org/api/#router-link) and a [`<router-view>`](https://router.vuejs.org/api/#router-view), so it requires Vue router to function. It comes with a link to a settings route by default (`/settings`), but this can be disabled by using the `noSettings` prop. If you choose to keep the settings link be sure that you actually make a settings page and make a route for it in your router. Also be sure that the paths provided in the links prop correspond to routes in the router. Nobody likes a dead link.

Here's what it looks like:

![SmApp Example](https://user-images.githubusercontent.com/4454291/67577055-bbdd7880-f70d-11e9-90fe-8d3edfcd4209.jpg)