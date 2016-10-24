# Create Nodes

```javascript
createNodes(VirtualNode)
```
- VirtualNode         - A virtual node object.


createNodes takes a Hypertext virtual node and returns it as DOM nodes that can be appended to the document.  

createNodes can be used to create the entire content of a page or a single interface. It is possible to convert multiple virtual trees nodes into DOM nodes.

_Future enhancements may look like this_
```
createNodes(VirtualNode1, VirtualNode2, VirtualNode3) 
// Returns an array of DOM trees.
```


