This package includes generalizable data visualizations in encapsulated components. 

## Install 
```
npm install @springmatter/dataviz
```
## Import
Import the components into your main file and register the them. This must be done before calling `new Vue()`.
```js
import components from "@springmatter/dataviz";
for (let c of components) {
  Vue.component(c.name, c);
}

new Vue({ ... });
```

All the components and CSS will then be globally available to all Vue components under your root.