```js
// Returns the number of items in the aph collection
aph('li').length

// Returns the current context. Defaults to the document.
aph('div').aph.context

// If an Apheleia instance was created by another Apheleia method, 
// you can access it while in the chain by using 'aph.owner'
aph('body').find('div').aph.owner // Returns the aph('body')
```