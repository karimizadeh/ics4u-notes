# Web Development - JavaScript DOM

DOM stands for **Document Object Model**.

When the browser loads an HTML page, it creates a live version of the page that JavaScript can access and change.

HTML is the starting file.

The DOM is the page as it currently exists in the browser.

JavaScript can use the DOM to:

- find elements,
- read content,
- change content,
- change styles,
- add classes,
- remove classes,
- create new elements,
- respond to events.

## Selecting Elements

HTML:

```html
<h1 id="page-title">Welcome</h1>
<p class="intro">This is my website.</p>
```

JavaScript:

```js
const title = document.querySelector("#page-title");
const intro = document.querySelector(".intro");
```

Common selectors:

| Selector | Meaning |
|---|---|
| `"#page-title"` | Element with ID `page-title` |
| `".intro"` | First element with class `intro` |
| `"p"` | First paragraph |
| `"nav a"` | First link inside nav |

To select multiple elements:

```js
const links = document.querySelectorAll("nav a");
```

### `querySelector` vs. `querySelectorAll`

| Method | Returns | Example |
|---|---|---|
| `querySelector()` | The first matching element | `document.querySelector(".card")` |
| `querySelectorAll()` | A list of all matching elements | `document.querySelectorAll(".card")` |

When using `querySelectorAll()`, you often need a loop.

```javascript
const cards = document.querySelectorAll(".card");

for (const card of cards) {
    card.classList.add("highlight");
}
```

### Avoiding `null` Errors

If JavaScript cannot find an element, `querySelector()` returns `null`.

```javascript
const button = document.querySelector("#missingButton");
console.log(button); // null
```

This causes an error:

```javascript
button.textContent = "Click me";
```

Safer version:

```javascript
if (button !== null) {
    button.textContent = "Click me";
}
```

## Reading Content

```javascript
const heading = document.querySelector("h1");
console.log(heading.textContent);
```

## Changing Content

```javascript
const heading = document.querySelector("h1");
heading.textContent = "Welcome to My Website";
```

Use `textContent` when inserting plain text.

Use `innerHTML` only when you intentionally want to insert HTML. `textContent` is usually safer.

## Changing CSS with JavaScript

```javascript
const box = document.querySelector(".box");
box.style.backgroundColor = "lightyellow";
```

This works, but for larger changes it is usually cleaner to add or remove a CSS class.

## Adding and Removing Classes

CSS:

```css
.hidden {
    display: none;
}

.highlight {
    background-color: yellow;
}
```

JavaScript:

```javascript
const message = document.querySelector("#message");

message.classList.add("highlight");
message.classList.remove("hidden");
message.classList.toggle("hidden");
```

## Example: Show and Hide Content

HTML:

```html
<button id="toggleButton">Show/Hide Details</button>
<p id="details" class="hidden">These are extra details about the project.</p>
```

CSS:

```css
.hidden {
    display: none;
}
```

JavaScript:

```javascript
const button = document.querySelector("#toggleButton");
const details = document.querySelector("#details");

button.addEventListener("click", function () {
    details.classList.toggle("hidden");
});
```

## Example: Image Gallery Interaction

HTML:

```html
<img id="mainImage" src="images/photo1.jpg" alt="Main gallery image">

<button id="photo1">Photo 1</button>
<button id="photo2">Photo 2</button>
```

JavaScript:

```javascript
const mainImage = document.querySelector("#mainImage");
const photo1Button = document.querySelector("#photo1");
const photo2Button = document.querySelector("#photo2");

photo1Button.addEventListener("click", function () {
    mainImage.src = "images/photo1.jpg";
    mainImage.alt = "First gallery image";
});

photo2Button.addEventListener("click", function () {
    mainImage.src = "images/photo2.jpg";
    mainImage.alt = "Second gallery image";
});
```

## Event Listeners

Slightly different from the Events above. This uses the DOM instead.


HTML:

```html
<button id="theme-button">Change Theme</button>
```

JavaScript:

```js
const button = document.querySelector("#theme-button");

button.addEventListener("click", function() {
    document.body.classList.toggle("dark-theme");
});
```

CSS:

```css
.dark-theme {
    background-color: #222;
    color: white;
}
```

This is better than writing JavaScript directly inside HTML because it separates:

- HTML structure
- CSS style
- JavaScript behaviour

## Creating Elements

JavaScript can create new elements.

```js
const list = document.querySelector("#task-list");

const item = document.createElement("li");
item.textContent = "Finish website homepage";

list.appendChild(item);
```
This is useful when a webpage needs to add new content based on user input.

Example: Add a task from an input.

HTML:

```html
<input id="taskInput" type="text">
<button id="addTaskButton">Add Task</button>
<ul id="taskList"></ul>
```

JavaScript:

```javascript
const taskInput = document.querySelector("#taskInput");
const addTaskButton = document.querySelector("#addTaskButton");
const taskList = document.querySelector("#taskList");

addTaskButton.addEventListener("click", function () {
    const taskText = taskInput.value;

    if (taskText !== "") {
        const item = document.createElement("li");
        item.textContent = taskText;
        taskList.appendChild(item);
        taskInput.value = "";
    }
});
```

## Mini Example: Complete Interactive Page

This example combines variables, conditionals, functions, events, DOM selection, and classes.

HTML:

```html
<h1>Study Timer</h1>
<input id="minutesInput" type="number" placeholder="Minutes">
<button id="startButton">Start</button>
<p id="timerMessage"></p>
```

CSS:

```css
.warning {
    color: red;
    font-weight: bold;
}
```

JavaScript:

```javascript
const minutesInput = document.querySelector("#minutesInput");
const startButton = document.querySelector("#startButton");
const timerMessage = document.querySelector("#timerMessage");

function createTimerMessage(minutes) {
    return "Study for " + minutes + " minutes. Then take a short break.";
}

startButton.addEventListener("click", function () {
    const minutes = Number(minutesInput.value);

    if (minutes <= 0) {
        timerMessage.textContent = "Please enter a valid number of minutes.";
        timerMessage.classList.add("warning");
    } else {
        timerMessage.textContent = createTimerMessage(minutes);
        timerMessage.classList.remove("warning");
    }
});
```
