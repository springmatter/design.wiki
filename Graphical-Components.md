This package consists of generalizable, encapsulated components for graphing data. Each component will render with dimensions scalable to the surrounding div. To avoid incomplete rendering, always place components within a div with a predefined width and height.

```html 
<template>
 <div class='container'>
  <DatavizComponent props='example'/>
 </div>
</template>

<style> 
.container { 
 width: 700px; 
 height: 500px;
}
</style>
```