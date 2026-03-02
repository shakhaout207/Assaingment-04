
## Answers to Questions

### 1. What is the difference between getElementById, getElementsByClassName, and querySelector / querySelectorAll?

Ans:getElementById() → selects one element by id.

getElementsByClassName() → selects all elements with the same class.

querySelector() → selects the first element using a CSS selector.

querySelectorAll() → selects all elements using a CSS selector.



### 2. How do you create and insert a new element into the 
DOM?
Ans:First, create a new element using document.createElement().
Then, add content using textContent or innerHTML.
Finally, insert it into the page using methods like appendChild() or append() on a parent element.

### 3. What is Event Bubbling? And how does it work?
Ans:Event Bubbling is when an event starts from the target element and then moves up to its parent elements automatically.
For example, if you click a button inside a div, the event first runs on the button, then on the div, then on the body.


### 4. What is Event Delegation in JavaScript? Why is it useful?
Ans:Event Delegation is a technique where you attach one event listener to a parent element instead of adding listeners to multiple child elements.
Because of event bubbling, the parent can detect which child triggered the event.
It is useful because it reduces code, improves performance, and works well with dynamically added elements.


### 5. What is the difference between preventDefault() and stopPropagation() methods?
Ans:preventDefault() stops the default behavior of an element (like stopping a form from submitting).

stopPropagation() stops the event from moving up to parent elements, preventing bubbling.


