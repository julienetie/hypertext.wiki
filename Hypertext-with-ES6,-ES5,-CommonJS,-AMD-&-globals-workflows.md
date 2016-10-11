# Hypertext with ES6, ES5, CommonJS, AMD & globals workflows

Hypertext is an ES6 plugin but has also been distributed for other common workflows. Please be aware that:
- You must use an ES6 module loader (such as jspm, webpack, rollup, etc) to use pre-assembled tags.
- If you are not using an ES6 module loader to load Hypertext, you will need to declare each tag using 
```javascript 
var div = assembly('div');
```
Otherwise you can import and immediately use:
```javascript 
div('Hello Mars!');
```
This prevents unnecessary globals as well as reducing code for module loaders that may not feature [tree shaking](https://blog.engineyard.com/2016/tree-shaking). 

  
## I want to use ES6:&nbsp;&nbsp;&nbsp;&nbsp; _```import hypertext from 'hypertext'```_

...

## I want to use CJS:&nbsp;&nbsp;&nbsp;&nbsp; _```var hypertext = require('hypertext')```_

...

## I want to use AMD:&nbsp;&nbsp;&nbsp;&nbsp; _```define(['hypertext'] , function (assembly)...```_

...

## I want to use globals:&nbsp;&nbsp;&nbsp;&nbsp; _```<script src="hypertext.js"></script>```_ 

...
