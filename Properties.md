## `aph` instance properties

```js
// Returns the current context. Defaults to the document.
aph('div').context

// If an Apheleia instance was created by another Apheleia method, 
// you can access it while in the chain by using 'aphParent'
aph('body').find('div').aphParent // Returns the aph('body')
```