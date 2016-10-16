



# loop() and or()

Loop and or are a simple wrappers to separate logic from templates by passing given data though to the callback. 
```javascript 
loop(<data>, <callback>, <supportData>);
```
- Ideally `loop()` should be used for generating repeat virtual nodes.
- `Loop()` does not create a loop or iterate. 
- An array of virtual node entries must be returned. 
- `SupportData` is optional.
- `data` and `supportData` can be of any type

```javascript 
or(<data>, <callback>, <supportData>);
```
- Ideally `or()` should be used for separating conditional logic from the template.
- `or()` is identical to loop except it expects a return value of either a virtual-node, array or string.

### Why use loop/ or
`loop()` and `or()` will keep your templates clean of logic but aware of the type of logic. 
The notation of html in a Hypertext template should be readable at a glance.
In some cases it may be more beneficial to use a variable as a surrogate.