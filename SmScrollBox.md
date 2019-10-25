```html
<SmScrollBox>
  <template #header>
    Header Content
  <template>
  Scrolling Content
</SmScrollBox>
```

`SmScrollBox` is a layout component intended for long scrolling content with a title or tool bar. It has two [slots](https://vuejs.org/v2/guide/components-slots.html) one default and one [named slot](https://vuejs.org/v2/guide/components-slots.html#Named-Slots) called `header` for the header content. 

The header will always have `height: 64px;` and `padding: 16px;`, and should only have one line of content or controls. The most common things to put in a header are titles and search controls.

The content box has no styling other than padding, so if you'd like to use special layout within it (like flexbox), you simply need to wrap your content in a flexbox element with `width: 100%;`.

All box-model dimensions of `SmScrollBox` element can be styled directly, and it can be put inside any other layout element.

Here's what it looks like:

![Screen Recording 2019-10-25 at 10 52 51 AM](https://user-images.githubusercontent.com/4454291/67581463-0ebb2e00-f716-11e9-9f74-b76bbb4a5c4f.gif)
