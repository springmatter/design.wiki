`@springmatter/components` requires Vue CLI 3 to work properly. We recommend you install via npm.

## Install
```
npm install @springmatter/components
```

## Import
Import the components into your main file and register the components. This must be done before calling `new Vue()`, and it will also automatically include our CSS files.

```js
import components from "@springmatter/components";
for (let c of components) { Vue.component(c.name, c); }

new Vue({ ... });
```

All the components and CSS will then be globally available to all Vue components under your root.