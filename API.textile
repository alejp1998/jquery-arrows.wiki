h1. The API

h2. Creating Arrows

Creating arrows will create a DOM element for each pair of matching endpoints (each <code>from</code> gets connected with every <code>to</code>).
The elements are appended to the specified <code>within</code> container.

```javascript
// connect every div with every other div
$('div').arrows();

// connect the two elements with IDs 'source' and 'destination'
$('#source, #destination').arrows();

// connect the element with ID 'parent' to each div of class 'child'
$().arrows({ from: '#parent', to: 'div.child' });

// connect the element with ID 'parent' to each div of class 'child'; count the divs
$('div.child').arrows({ from: '#parent' }).length;
```

|_. Option |_. Value |_. Default |_. Example |
|_. class | Class name(s) given to each created element | 
```javascript
'arrow'
```
 | 
```javascript
$('.example').arrows({
  'class': 'relation sibling'
});
```
 |
|_. from | A jQuery selector.
Connect each matching element with each <code>to</code> element. | The collection itself
 | 
```javascript
$('.example').arrows({
  from: '#center'
});
```
 |
|_. tag | The tag name for created DOM elements.
Please note that this is a non-standard HTML element by default. | 
```javascript
'arrow'
```
 | 
```javascript
$('.example').arrows({
  tag: 'div'
});
```
 |
|_. to | A jQuery selector.
Connect each <code>from</code> element with each matching element. | The collection itself
 | 
```javascript
$('#center').arrows({
  to: '.example'
});
```
 |
|_. within | A jQuery selector.
Created elements are appended to the matching element. | 
```javascript
':root'
```
 | 
```javascript
$('.example').arrows({
  within: '#svg-arrows'
});
```
 |

h2. Removing

The <code>remove</code> method removes the given connections from the DOM.
This method can either be applied to the created connection elements or the connected elements.

```javascript
// remove all connections from every element with class 'disabled'
$('.disabled').arrows('remove');
```

h2. Updating

The <code>update</code> method re-calculates the given connections' position.
This method can either be applied to the created connection elements or the connected elements.

```javascript
// update all connections meeting elements with class 'moving-part'
$('.moving-part').arrows('update');
```