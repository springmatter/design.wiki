```html
<SmCard
  title="Title"
  subtitle="Subtitle"
  sidetitle="SideTitle"
  modal
  expandable
>
  Content
  <template #below-fold>
    Content to show upon expanding card.
  </template>
</SmCard>
```
| Prop | Required | Type | Valid | Description |
| ---- | ---------| ---- | ----- | ----------- |
| `title` | no | String | any string | Card title |
| `subtitle` | no | String | any string | Card subtitle |
| `sidetitle` | no | String | any string | Card sidetitle |
| `modal` | no | Boolean | -- | Displays the card as a modal popup |
| `expandable` | no | Boolean | -- | Adds functionality to expand and compress card |

`SmCard` is fundamentally a div with a border with some optional titles. It is a fundamental building block to all apps designed with `@springmatter/design`. Cards have two primary purposes. The first is to contain medium/large amounts of information that are supposed to be sectioned off from the main content. The second is to encapsulate small chunks of information that will typically be displayed in a list. You should almost never use a card to contain your main content, since this results in a nauseating double frame and disturbs the hierarchy of the information.

You can supply `SmCard` with an optional `title`, `subtitle`, or `sidetitle` which will be automatically styled and positioned for you. Other than that, `SmCard` has no styling except for the border and some padding. This means you can safely put any content you'd like inside an `SmCard`. You can even put layout components like `SmScrollBox` inside of a card, which is a semi-common use case.

If you put an `SmCard` inside of an `SmButton` or an `<a>`, it will automatically display a pointer cursor and a blue border on hover. This is useful when you have a list of cards that link to other pages.

If you use the `modal` prop, `SmCard` will display as a modal above all other content. It is the user's responsibility to show and hide the modal. It is best to use a boolean variable in your component's data object coupled with a simple `v-if` directive directly on the `SmCard`

An `expandable` card should be wrapped with a div of defined width to maintain a constant width upon expanding. The slot for extra content can be accessed with `#below-fold` in the template tag. Click anywhere on the card to expand or contract. 

Here's what basic cards look like:

![cards](https://user-images.githubusercontent.com/4454291/67586946-cfdea580-f720-11e9-98aa-da98d98684fc.jpg)
![expanded](https://user-images.githubusercontent.com/26697716/68155653-1b126880-ff18-11e9-80e1-26dcd29be12d.png)

And here's some examples of cards in the wild:

![cards1](https://user-images.githubusercontent.com/4454291/67587213-614e1780-f721-11e9-849c-dedd766fe731.jpg)
![cards2)](https://user-images.githubusercontent.com/4454291/67587216-657a3500-f721-11e9-8c05-c026f43577ee.jpg)
![cards3](https://user-images.githubusercontent.com/4454291/67587218-66ab6200-f721-11e9-91d7-fd439030bb7e.jpg)
