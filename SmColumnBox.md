```html
<SmColumnBox>
  <template #left>
    Left Column Content
  </template>
  Main Content
  <template #right>
    Right Column Content
  </template>
</SmColumnBox>
```

`SmColumnBox` is a basic and versatile layout component based on flexbox that allows you to have one or two side panels next to a flexible main content area. Under the hood it has three [slots](https://vuejs.org/v2/guide/components-slots.html), one default and two [named](https://vuejs.org/v2/guide/components-slots.html#Named-Slots), that you can use to place your content.

The slots are simply named `right` and `left`. The side bars will grow or shrink depending on their contents. A common use case is to use an [`<SmCard>`](https://github.com/springmatter/design/wiki/SmCard) with a fixed width. The main content area will always fill any space left over by the side bars.

All box-model dimensions of `SmColumnBox` can be styled directly, and it can be put inside any other layout element.

Here's what it looks like with an `<SmCard>` in each side bar:

![column box example](https://user-images.githubusercontent.com/4454291/67578671-f399ef80-f710-11e9-9bbf-2f28e61ff37b.jpg)