# `aph` Static Methods

### Executing code only after page has fully loaded
`aph` also provides a simple way to execute a callback when the page has finished loading.

```javascript
aph.onDOMLoaded(function() {
 console.log('This will only appear after the DOM has finished loading.')
})
```

### Extending

```javascript
// Plugs in new methods to the Apheleia prototype
aph.plug(key, function(){
  ...
})
```

Extends the `Apheleia` prototype with the passed method. `this` references the Apheleia object.

**Example - a chainable log function:**

```javascript
aph.plug('log', function() {
    this.each((item, index) => {
      console.log(index, item)
    })
    return this
  })
```