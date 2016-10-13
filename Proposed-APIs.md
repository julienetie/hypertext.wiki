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

# loop

The loop method allows for all types of looping. It uses a reducer to ensure the returned array has no empty keys. You can choose the number of iterations using the iterations parameter. <callback>, <iterations> combination has no loop but allows you to specify your own providing an array without empty keys is returned. 

```javascript
loop(Array | Object | JSON, callback[currentValue, index, data], iterations);
// data, callback, iterations
// or 
// data, callback
// or
// callback, iterations
// or
// callback, anyData
// or
// callback 

```
# or

The or method is a function that takes a number of VDom nodes and returns an array of the ones that meets the condition. or is only a visual sugar for elements that are conditional. a single variable can be used instead.

```javascript 

let callback = (node1, node2)=>{
 if(fwefwe){
   return [node1];
 }else if(
   return [node2];
 )else{
   return [node1, node2];
 }
}

or(
   node1,
   node2,
   callback
) 

```
