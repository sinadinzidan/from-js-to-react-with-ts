# Day 7 — DOM Manipulation

## 🎯 What You'll Learn Today

- What the DOM is and why it's important
- How to select HTML elements with JavaScript
- How to change the content and appearance of elements
- How to create new elements and add them to the page
- How to respond to user interactions (clicks, typing, etc.)

## 📚 The Big Picture

Yesterday you learned about destructuring and spread operators. Today you'll learn about DOM manipulation - how to make web pages interactive! The DOM (Document Object Model) is like a blueprint of your HTML page that JavaScript can read and modify. Think of it like being able to rearrange furniture in a room by giving instructions.

## 🔍 Step-by-Step Learning

### What Is the DOM?

The DOM is a representation of your HTML page that JavaScript can understand and modify. It's like a tree structure where each HTML element is a branch or leaf.

**Real-world analogy:** A house blueprint

- HTML is like the architectural plans
- The DOM is like a 3D model you can modify
- JavaScript is like the contractor who makes changes

### How to Access the DOM

```javascript
// Wait for the page to load before running JavaScript
document.addEventListener("DOMContentLoaded", function () {
  // Your code goes here
});

// Or use this simpler approach (if script is at the bottom of HTML)
// Your code goes here
```

## 🎯 Selecting Elements

### Selecting by ID

```javascript
// HTML: <div id="myDiv">Hello World</div>
let element = document.getElementById("myDiv");
console.log(element); // The div element
```

### Selecting by Class

```javascript
// HTML: <p class="highlight">This is highlighted</p>
let elements = document.getElementsByClassName("highlight");
console.log(elements); // HTMLCollection of elements with class "highlight"
```

### Selecting by Tag Name

```javascript
// HTML: <p>Paragraph 1</p> <p>Paragraph 2</p>
let paragraphs = document.getElementsByTagName("p");
console.log(paragraphs); // HTMLCollection of all <p> elements
```

### Modern Selection Methods

```javascript
// Select first element matching CSS selector
let element = document.querySelector("#myDiv");
let element2 = document.querySelector(".highlight");

// Select all elements matching CSS selector
let elements = document.querySelectorAll("p");
let elements2 = document.querySelectorAll(".highlight");
```

## ✏️ Changing Content

### Changing Text Content

```javascript
let element = document.getElementById("myDiv");

// Change the text content
element.textContent = "New text content";

// Change HTML content (be careful with this!)
element.innerHTML = "<strong>Bold text</strong>";
```

### Changing Attributes

```javascript
let image = document.getElementById("myImage");

// Change the src attribute
image.src = "new-image.jpg";

// Change the alt attribute
image.alt = "New description";

// Add a new attribute
image.setAttribute("data-id", "123");
```

### Changing Styles

```javascript
let element = document.getElementById("myDiv");

// Change individual style properties
element.style.color = "red";
element.style.backgroundColor = "yellow";
element.style.fontSize = "20px";

// Or change multiple styles at once
element.style.cssText =
  "color: red; background-color: yellow; font-size: 20px;";
```

## 🆕 Creating New Elements

### Creating and Adding Elements

```javascript
// Create a new paragraph element
let newParagraph = document.createElement("p");

// Set its content
newParagraph.textContent = "This is a new paragraph!";

// Add it to the page
document.body.appendChild(newParagraph);

// Or add it to a specific element
let container = document.getElementById("container");
container.appendChild(newParagraph);
```

### Creating Elements with Attributes

```javascript
// Create a new image element
let newImage = document.createElement("img");

// Set attributes
newImage.src = "image.jpg";
newImage.alt = "A beautiful image";
newImage.className = "my-image";

// Add to page
document.body.appendChild(newImage);
```

## 🎧 Responding to Events

### Click Events

```javascript
let button = document.getElementById("myButton");

button.addEventListener("click", function () {
  console.log("Button was clicked!");
  alert("Hello from the button!");
});
```

### Input Events

```javascript
let input = document.getElementById("myInput");

input.addEventListener("input", function (event) {
  console.log("User typed:", event.target.value);
});
```

### Multiple Event Types

```javascript
let element = document.getElementById("myElement");

// Mouse events
element.addEventListener("mouseover", function () {
  element.style.backgroundColor = "lightblue";
});

element.addEventListener("mouseout", function () {
  element.style.backgroundColor = "white";
});
```

## 🗑️ Removing Elements

### Removing Elements

```javascript
let element = document.getElementById("myElement");

// Remove the element from its parent
element.remove();

// Or remove a child element
let parent = document.getElementById("parent");
let child = document.getElementById("child");
parent.removeChild(child);
```

## 💻 Task: Interactive Counter

Build a small counter with + and - buttons using vanilla JavaScript.

### Step 1: Understanding the Task

We want to create:

1. A counter that starts at 0
2. A + button that increases the counter
3. A - button that decreases the counter
4. Display the current count
5. Make it all interactive with JavaScript

### Step 2: HTML Structure

First, create this HTML file:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Interactive Counter</title>
    <style>
      body {
        font-family: Arial, sans-serif;
        text-align: center;
        margin-top: 50px;
      }
      .counter-container {
        display: inline-block;
        padding: 20px;
        border: 2px solid #333;
        border-radius: 10px;
        background-color: #f0f0f0;
      }
      .counter-display {
        font-size: 2em;
        margin: 20px 0;
        padding: 10px;
        background-color: white;
        border: 1px solid #ccc;
        border-radius: 5px;
      }
      button {
        font-size: 1.5em;
        padding: 10px 20px;
        margin: 0 10px;
        border: none;
        border-radius: 5px;
        cursor: pointer;
      }
      .increment {
        background-color: #4caf50;
        color: white;
      }
      .decrement {
        background-color: #f44336;
        color: white;
      }
      button:hover {
        opacity: 0.8;
      }
    </style>
  </head>
  <body>
    <div class="counter-container">
      <h1>Interactive Counter</h1>
      <div class="counter-display" id="counter">0</div>
      <button class="increment" id="incrementBtn">+</button>
      <button class="decrement" id="decrementBtn">-</button>
    </div>

    <script src="script.js"></script>
  </body>
</html>
```

### Step 3: JavaScript Code

Create a file called `script.js`:

```javascript
// Wait for the page to load
document.addEventListener("DOMContentLoaded", function () {
  // Get references to elements
  let counterDisplay = document.getElementById("counter");
  let incrementBtn = document.getElementById("incrementBtn");
  let decrementBtn = document.getElementById("decrementBtn");

  // Initialize counter
  let count = 0;

  // Function to update the display
  function updateDisplay() {
    counterDisplay.textContent = count;
  }

  // Increment button event listener
  incrementBtn.addEventListener("click", function () {
    count++;
    updateDisplay();
    console.log("Counter increased to:", count);
  });

  // Decrement button event listener
  decrementBtn.addEventListener("click", function () {
    count--;
    updateDisplay();
    console.log("Counter decreased to:", count);
  });

  // Initialize the display
  updateDisplay();
});
```

### Step 4: Test Your Counter

1. Open the HTML file in your browser
2. Click the + button to increase the counter
3. Click the - button to decrease the counter
4. Check the browser console to see the log messages

### Step 5: Bonus Challenges

1. Add a reset button that sets the counter back to 0
2. Add keyboard support (arrow keys to increment/decrement)
3. Change the color of the counter display based on the value
4. Add a maximum and minimum limit to the counter
5. Save the counter value in localStorage so it persists between page reloads

## 🧠 Reflection

How does the browser repaint when DOM changes?

**Think about:**

- What happens when you change an element's style or content?
- Why is it important to wait for the DOM to load before running JavaScript?
- How do event listeners help make web pages interactive?
- What are the benefits of separating HTML, CSS, and JavaScript?

**Write your answer here:**

```
[Your reflection goes here - just a few sentences about what you learned]
```

## 📖 Additional Reading

- [MDN: Document Object Model](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model)
- [MDN: Element](https://developer.mozilla.org/en-US/docs/Web/API/Element)
- [MDN: EventTarget.addEventListener()](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener)

## ✅ Success Criteria

- [ ] I understand what the DOM is and how it works
- [ ] I can select HTML elements using different methods
- [ ] I can change the content and appearance of elements
- [ ] I can create new elements and add them to the page
- [ ] I can add event listeners to respond to user interactions
- [ ] I understand how to remove elements from the page
- [ ] I successfully created an interactive counter
- [ ] I can debug DOM manipulation issues
- [ ] I understand the relationship between HTML, CSS, and JavaScript

## 🎉 Congratulations!

You've learned how to make web pages interactive! DOM manipulation is the foundation of modern web development. Tomorrow we'll learn about modules and imports - how to organize your JavaScript code into separate files and reuse code across different parts of your application!
