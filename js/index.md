---
title: JavaScript
---
### Delete all HTML elements by class in pure JS

```js
document.getElementsByClassName('...').forEach(function(el){ el.parentElement.removeChild(el) })
```