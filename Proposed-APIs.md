# Alternative `loop()` and `or()` 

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


### queryVirtualNodes
Locate a referenced virtual node in a virtual tree by:
- class 
- id
- attribute +or value
- key
- event

### removeVirtualNode
Removes the referenced virtual node

### replaceVirtualNode
Replace a virtual node with another

### addChild
Add a virtual node as a child of an existing node at a specific index

### reinsertChild
Change the index of an existing virtual child node

### swapChildren
A fancy wrapper for re-insert to swap two existing virtual child nodes

### createVirtualNodes:whiteSpaceRules: trim | no-trim | TAB | LF |CR | SPC
Full options for selecting what type of white space to exclude.
(Remove array and use a string separated by the pipe)

### Array as parent-less virtual node
With Patch, createNodes & diff accept arrays of virtual trees by applying a document fragment that appends each key.

### starboy signature
Add starboy signature for each node.