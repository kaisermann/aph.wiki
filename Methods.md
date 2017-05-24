### aph()

```javascript
aph(element|aph|selector[, context])
```

Initializes a new instance of Apheleia with the specified or created elements.

If creating an element, a attribute object can be passed (pairs of attribute names and values) to assign them to the recently created element.

If the first argument is a string between `<` and `>`, aph will create the element, otherwise, it will search for it on the passed context (second parameter).

**Examples:**

```javascript
// Creates an an empty <img> element
aph('<img>')

// Search for all img elements
aph('img')
aph(document.querySelector('img'))
aph(document.querySelectorAll('img'))

// Search for all img elements inside the <main> tag
aph('img', 'main')
aph('img', aph('main'))
aph('img', document.querySelector('main'))

// Search for all img elements in the document since the context does not exist
aph('img', document.querySelector('non-existent'))
```

### Manipulating aph()
```javascript
// Iterates through all loaded elements
aph(...).each(function(element, index) { ... })

// Returns a new filtered Apheleia instance
aph(...).filter(function(item, index) { ... })

// Returns a new Apheleia instance with the discovered elements
// Otherwise, it returns all found elements.
aph(...).find(selector)

// Returns a new Apheleia instance with a portion of the original collection
aph(...).slice(begin[, end])

// Returns all elements. If index is defined, returns only the specified item.
aph(...).get([index])
```

### Manipulating the element

#### Inner HTML
```javascript
// Gets the HTML code of an element
aph(...).html()

// Rewrites an element HTML code
aph(...).html('<div class="test-class"></div>')
aph(...).html(aph('<div>').addClass('test-class'))
aph(...).html([
  aph('<div>'), 
  document.createElement('div')
])
```

#### Data and properties
```javascript
// Gets the specified attribute value (first element only)
aph(...).attr(key)

// Sets the specified attributes (all elements)
aph(...).attr(key, value)
aph(...).attr({ 
  key: value, 
  key: value,
  ...
})

// Same as .attr(...), but with data-attributes
aph(...).data(key)
aph(...).data(key, value)
aph(...).data({
  key: value, 
  key: value,
  ...
})

// Gets the specified node property (first element only)
aph(...).prop(key)

// Sets the specified properties (all elements)
aph(...).prop(key, value)
aph(...).prop({
  key: value, 
  key: value,
  ...
})
```
#### Classes

```javascript
// Toggles the specified class
aph(...).toggleClass(className)

// Adds the specified class(es)
aph(...).addClass(className|arrayOfClassNames)

// Removes the specified class(es)
aph(...).removeClass(className|arrayOfClassNames)

// Checks if at least one element has the specified class.
// If every = true, checks if all elements have the specified class
aph(...).hasClass(className, every = false)
```
### Manipulating the DOM
```javascript
// Appends the current aph elements to all passed nodes
aph(...).appendTo(HTMLElement|aph|Selector)

// Appends the passed elements to all of an aph elements
aph(...).append(HTMLElement|aph|Selector)

// Prepends the current aph elements to all passed nodes
aph(...).prependTo(HTMLElement|aph|Selector)

// Prepends the passed elements to all of an aph elements
aph(...).append(HTMLElement|aph|Selector)

// Deletes all elements from the DOM
aph(...).delete()
```

### Methods and Events
```javascript
// Calls a HTML Node function. Same as node.functionName(argsArray[0], argsArray[1], ...)
aph(...).exec(functionName, argsArray)

// Makes all elements listen for the specified events (separated by spaces)
aph(...).on(events, callbackFn)

// Makes all elements remove the listener for the specified events (separated by spaces)
aph(...).off(events, callbackFn)

// Same as .on but fires only once
aph(...).once(events, callbackFn)
```

## Chaining
Almost all methods can be chained for a more fluid code.

#### Example 1:
Creating an `img` element

```javascript
const aImg = aph('<img>')
  .attr({ src: 'https://lorempixel.com/500/500', id: 'test-img' })
  .addClass('img-responsive')
  .toggleClass('is-active')
  .prop('isControlled', false)
  .on('load', () => {
    console.log('Image loaded! Let\'s put it in the body.')
    aImg.appendTo(document.body))
  })
```

Result:
```html
<img src="https://lorempixel.com/500/500" id="text-img" class="img-responsive is-active">
```

#### Example 2:
Creating a basic page structure
```javascript
aph(document.body)
  .prepend(
    aph('<div>')
    .addClass('page-content')
    .append(
      [
        aph('<header>'),
        aph('<aside>'),
        aph('<main>').append(
          aph('<div>')
          .addClass('main-content')
          .prop('textContent', 'Hello wooooorld!')
        ),
        aph('<footer>')
      ]
    )
  )
```

Result:
```html
<div class="page-content">
  <header></header>
  <aside></aside>
  <main>
    <div class="main-content">
      Hello wooooorld!
    </div>
  </main>
  <footer></footer>
</div>
```