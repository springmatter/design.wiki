`@springmatter/dataviz` requires Vue CLI 3 to work properly. We recommend you install via npm.

## Install 
```
npm install @springmatter/dataviz
```
## Import
Import components individually into your main file and register the them. This must be done before calling `new Vue()`.
```js
import LinePlot from "@springmatter/dataviz/LinePlot.vue";
Vue.component(LinePlot.name, LinePlot);

new Vue({ ... });
```

All the components and CSS will then be globally available to all Vue components under your root.