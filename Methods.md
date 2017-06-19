### $$()

```javascript
$$(element|aph|selector[, context[, metaObject]])
```

Initializes a new instance of Apheleia with the specified or created elements.

If the first argument is a string between `<` and `>`, aph will create the element, otherwise, it will search for it on the passed context (second parameter).

The meta object is an arbitrary data object, useful to pass custom data to the instance.

**Examples:**

```javascript
// Creates an an empty <img> element
$$('<img>')

// Creates an <img> element with a src and alt
$$('<img src="http://placehold.it/500x500" alt="placeholder"/>')

// Search for all img elements
$$('img')
$$(document.querySelector('img'))
$$(document.querySelectorAll('img'))

// Search for all img elements inside the <main> tag
$$('img', 'main')
$$('img', $$('main'))
$$('img', document.querySelector('main'))

// Search for all img elements in the document since the context does not exist
$$('img', document.querySelector('non-existent'))
```

### Manipulating aph
```javascript
// Iterates through all loaded elements
$$(...).forEach(function(element, index) { ... })

// Returns a new filtered Apheleia instance
$$(...).filter(function(item, index) { ... })

// Returns a new Apheleia instance with the discovered elements
// Otherwise, it returns all found elements.
$$(...).find(selector)

// Returns all elements as an array
$$(...).asArray([index])
```

### Manipulating the element

`aph` allows you to use Vanilla JS methods as if you're manipulating single elements in a collection context. This way, you can set attributes, remove or add classes, etc, with Vanilla JS syntax.

#### Inner HTML
```javascript
// Gets the HTML of all elements
$$(...).html()

// Rewrites an element HTML code
$$(...).html('<div class="test-class"></div>')
$$(...).html($$('<div>').classList.add('test-class'))
$$(...).html([
  $$('<div>'), // Passing another node collection (Apheleia, NodeList, HTMLCollection...)
  document.createElement('div') // Passing raw nodes
])
```

#### Data and properties
```javascript
// Gets the specified attribute value of all elements
$$(...).getAttribute(key)

// Sets the specified attributes of all elements
$$(...).setAttribute(key, value)
$$(...).setAttribute({ 
  key: value, 
  key2: value2,
  ...
})

// Gets the specified property of all elements
$$(...).get(key)

// Sets the specified properties of all elements
$$(...).set(key, value)
$$(...).set({
  key: value, 
  key2: value2,
  ...
})
```
#### Classes

```javascript
// Toggles the specified class
$$(...).classList.toggle(className)

// Adds the specified class(es)
$$(...).classList.add(className, [className2, [className3...]])

// Removes the specified class(es)
$$(...).classList.remove(className, [className2, [className3...]])

// Return an array of booleans
$$(...).classList.contains(className)

// If at least one element has the specified class
$$(...).classList.contains(className).some(res => res) 

// If all elements have the specified class
$$(...).classList.contains(className).every(res => res) 
```

### Manipulating the DOM
```javascript
// Appends the current aph elements to all passed nodes
$$(...).appendTo(HTMLElement|aph|Selector)

// Appends the passed elements to all of an aph elements
$$(...).append(HTMLElement|aph|Selector)

// Prepends the current aph elements to all passed nodes
$$(...).prependTo(HTMLElement|aph|Selector)

// Prepends the passed elements to all of an aph elements
$$(...).append(HTMLElement|aph|Selector)

// Deletes all elements from the DOM
$$(...).detach()
```

### Methods and Events
```javascript
// Makes all elements listen for the specified event
$$(...).addEventListener(events, callbackFn)

// Makes all elements remove the listener for the specified event
$$(...).removeEventListener(events, callbackFn)
```

## Chaining
Almost all methods can be chained for a more fluid code.

#### Example 1:
Creating an `img` element

```javascript
const aImg = $$('<img>')
  .setAttribute({ src: 'https://lorempixel.com/500/500', id: 'test-img' })
  .classList.add('img-responsive')
  .set('isControlled', false)
  .addEventListener('load', () => {
    console.log('Image loaded! Let\'s put it in the body.')
    aImg.classList.add('is-active').appendTo('body')
  })
```

Result:
```html
<img src="https://lorempixel.com/500/500" id="text-img" class="img-responsive is-active">
```

#### Example 2:
Creating a basic page structure
```javascript
$$(document.body)
  .prepend(
    $$('<div>')
    .classList.add('page-content')
    .append(
      [
        $$('<header>'),
        $$('<aside>'),
        $$('<main>').append(
          $$('<div>')
          .classList.add('main-content')
          .set('textContent', 'Hello wooooorld!')
        ),
        $$('<footer>')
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