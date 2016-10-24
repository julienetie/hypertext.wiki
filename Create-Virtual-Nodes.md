# Create Virtual Nodes

```javascript
createVirtualNodes(Element,WhiteSpaceRules)
```
- Element         - HTMLElement or selector string.
- WhiteSpaceRules - Array of white space rule strings.

The first parameter takes an HTMLElement or selector string _e.g. `'.side-bar'` to return a hypertext virtual tree that can be diffed, patched, modified and re-created back into DOM nodes via `createNodes()`.

White space rules allow you to specify the types of white space you would like to preserve when creating a new virtual tree. Currently the only two options are `'ignore-trim'` and `'trim'`. The default is "trim". 

createVirtualNodes can be used to convert the entire content of a page or a single interface into a virtual tree. It is possible to convert multiple existing DOM nodes into virtual trees.

_Future enhancements may look like this_
```
createVirtualNodes(Element1, Element2, Element3,...,WhiteSpaceRules) 
// Returns an array of virtual nodes.
```


