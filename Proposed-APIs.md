# CreateVTree
```
createVTree(<HTMLElement>,<destroy on return>);
```

CreateVTree() takes an HTML element that contains children and returns its virtual DOM representation.

```javascript
var bodyTree = createVTree(document.body); // Returns a VTree
```
```javascript
var bodyTree = createVTree(document.body); // Removes the original element & children, returns a VTree
```

You can include a createdVTree inside hypertext as a child node.

```javascript
div({class:'container'},
  section({id: 'wrapper'},
    div('some div'),
    bodyTree
  )
)
```
# renderAll

The render all API will:
1. Store all interfaces (existing _by createVTree_, and created _by createNodes_) in a single registry.
2. Compile all trees into one single tree.
3. Trigger the render of the master tree when any tree is created/  patched.

Trees that are not included are rendered separately as normal.
```javascript 
renderAll(tree, tree, tree)
```
You can only call renderAll once.

# Alternate `loop()` and `or()` 

With loop() and or() you provide `<data>, <callback>, <supportData>`.

## loop()

### To repeat an element use  
`< vNode | String | Array >, <Iterations>`

```javascript 
loop(div('Hello World!'),5) 
/*
<div>Hello World!</div>
<div>Hello World!</div>
<div>Hello World!</div>
<div>Hello World!</div>
<div>Hello World!</div>
*/
```

### Shorthand to create elements to data  

`< vNode | String | Array , [nodeType] >, <data>, <property>...`

```javascript

let data = {
    jack: {age: 30, job: 'Teacher'},
    steven: {age: 21, job: 'Administrator'},
    karen: {age: 27, job: 'Software Engineer'}
}

loop(h2({class:'details'},'@text'),data,'job') 
/*
<h2 class="details">Teacher</div>
<h2 class="details">Administrator</div>
<h2 class="details">Software Engineer</div>
*/
```

The two types are `@text` and `@attr`.
It is also possible to do...

```javascript
loop(h2('@text'),data,'reptile','snake','blackMamba')  // Gets data.someProp.reptile.snake.blackMamba 
```

## or()

### Render elements conditionally  
`< vNode | String | Array >..., <callback>`

```javascript 

let condition = ()=>{
  let choice = 'second'; // Assume some external logic has chosen 2  

  switch(choice){
    case 'first':
      return 0;
    case 'second':
      return 1:
    case 'third':
      return 2;
  }
} 

or(
   div('Element 1'),
   a({href:'#'},'Element 2'),
   span('Element 3'),
   condition
)
/*
<a href="#">Element 2</a>
*/
```
The callback must return a single index or an array of indices to determine element/s to be rendered