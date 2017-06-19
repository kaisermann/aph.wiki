### Extending

Extends the `Apheleia` prototype with the passed method. `this` references the Apheleia object.

```javascript
$$.fn['fnName'] = function() {
  ...
})
```

### Searching elements

A smarter query selector method. It returns the raw `NodeList`.

```js
$$.querySelector(selector[, context])
```

### Wrapping

Wraps a generic collection. If it's a `NodeList`, `HTMLCollection`, `Apheleia Collection` or any `Element collection`, a new `Apheleia Collection` is returned. If anything else, it returns an `Apheleia Proxy`, which allows you to use the collection type methods as if you're dealing with a single element.

```js
$$.wrap(genericColellection)
```