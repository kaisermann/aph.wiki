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