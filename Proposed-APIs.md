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

