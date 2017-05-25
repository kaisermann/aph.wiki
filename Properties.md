```js
// Returns the number of items in the aph collection
aph('li').length

// Returns the current context. Defaults to the document.
aph('div').meta.context

// If an Apheleia instance was created by another Apheleia method, 
// you can access it while in the chain by using 'meta.parent'
aph('body').find('div').meta.parent // Returns the aph('body')
```