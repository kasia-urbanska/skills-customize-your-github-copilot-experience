# 📘 Assignment: JavaScript Basics - Interactive Study Card

## 🎯 Objective

Build a plain HTML, CSS, and JavaScript study card that uses variables, functions, click events, and DOM updates to display and navigate study topics.

## 📝 Tasks

### 🛠️ Create the Study Card

#### Description
Create a page that displays one study topic and a button for revealing its definition.

#### Requirements
Completed program should:

- Display a topic title in a page element.
- Display a definition in a separate page element.
- Include a button labeled `Show Definition`.
- Hide the definition when the page first loads.
- Use variables to store the current topic and definition.

### 🛠️ Add the Reveal Interaction

#### Description
Use JavaScript to reveal the definition when the student selects the button.

#### Requirements
Completed program should:

- Use `document.getElementById()` to access the definition element.
- Use `textContent` to display the definition.
- Attach a click handler with `addEventListener()`.
- Show the definition without refreshing the page.

### 🛠️ Navigate Between Topics

#### Description
Add a second button that displays the next study topic and hides the previous definition.

#### Requirements
Completed program should:

- Include a button labeled `Next Topic`.
- Store at least three study topics in an array or object.
- Use a function to update the topic and definition displayed on the page.
- Advance to the next topic when the button is clicked.
- Show a clear message when the final topic has been reached.
