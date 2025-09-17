# Week-5-Assignment-
Fronted end website assignments 
📁 Project Folder Structure
project/
│
├── index.html
├── style.css
└── script.js

index.html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>JavaScript Assignment Project</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1>JavaScript Assignment Demo</h1>
    <p>This page demonstrates variables, functions, loops, and DOM interactions.</p>
  </header>

  <main>
    <section id="variables">
      <h2>Variables & Conditionals</h2>
      <p id="greeting"></p>
    </section>

    <section id="functions">
      <h2>Functions</h2>
      <button onclick="sayHello()">Click to Say Hello</button>
      <button onclick="calculateSum()">Calculate Sum</button>
      <p id="functionOutput"></p>
    </section>

    <section id="loops">
      <h2>Loops</h2>
      <button onclick="showNumbers()">Show Numbers</button>
      <button onclick="showFruits()">Show Fruits</button>
      <ul id="loopOutput"></ul>
    </section>

    <section id="dom">
      <h2>DOM Interactions</h2>
      <button onclick="changeColor()">Change Background Color</button>
      <button onclick="addItem()">Add List Item</button>
      <button onclick="toggleText()">Toggle Text</button>
      <p id="domText">This is a sample text to toggle.</p>
      <ul id="domList"></ul>
    </section>
  </main>

  <footer>
    <p>© 2025 JavaScript Assignment Demo</p>
  </footer>

  <script src="script.js"></script>
</body>
</html>

style.css (optional styling)
/* General page styling */
body {
  font-family: Arial, sans-serif;
  margin: 0;
  padding: 20px;
  background-color: #f7f9fc;
  color: #333;
}

/* Section styling */
section {
  margin: 20px 0;
  padding: 15px;
  background: #ffffff;
  border-radius: 10px;
  box-shadow: 0 2px 5px rgba(0,0,0,0.1);
}

/* Buttons */
button {
  margin: 5px;
  padding: 8px 15px;
  border: none;
  background: #007BFF;
  color: white;
  font-weight: bold;
  border-radius: 5px;
  cursor: pointer;
}

button:hover {
  background: #0056b3;
}

script.js
/***************************************
 * Part 1: Variables & Conditionals
 ***************************************/
let userName = "Abdi";
let isStudent = true;
let hour = new Date().getHours();

let greetingMessage = "";

// Conditional check for greeting
if (hour < 12) {
  greetingMessage = `Good Morning, ${userName}!`;
} else if (hour < 18) {
  greetingMessage = `Good Afternoon, ${userName}!`;
} else {
  greetingMessage = `Good Evening, ${userName}!`;
}

// DOM Interaction 1: Display greeting
document.getElementById("greeting").textContent = greetingMessage;


/***************************************
 * Part 2: Functions
 ***************************************/
// Function 1: Simple greeting
function sayHello() {
  document.getElementById("functionOutput").textContent = "Hello from sayHello() function!";
}

// Function 2: Calculate sum of numbers
function calculateSum() {
  let a = 10, b = 20;
  let sum = a + b;
  document.getElementById("functionOutput").textContent = `The sum of ${a} and ${b} is ${sum}`;
}


/***************************************
 * Part 3: Loops
 ***************************************/
// Loop 1: Display numbers from 1 to 5
function showNumbers() {
  let output = "";
  for (let i = 1; i <= 5; i++) {
    output += `<li>Number: ${i}</li>`;
  }
  document.getElementById("loopOutput").innerHTML = output;
}

// Loop 2: Display fruits from an array
function showFruits() {
  let fruits = ["Apple", "Banana", "Mango", "Orange"];
  let output = "";
  fruits.forEach(fruit => {
    output += `<li>${fruit}</li>`;
  });
  document.getElementById("loopOutput").innerHTML = output;
}


/***************************************
 * Part 4: DOM Interactions
 ***************************************/
// DOM Interaction 2: Change background color
function changeColor() {
  document.body.style.backgroundColor = 
    document.body.style.backgroundColor === "lightyellow" ? "#f7f9fc" : "lightyellow";
}

// DOM Interaction 3: Add new item to list
function addItem() {
  let ul = document.getElementById("domList");
  let li = document.createElement("li");
  li.textContent = "New List Item";
  ul.appendChild(li);
}

// DOM Interaction 4: Toggle text content
function toggleText() {
  let text = document.getElementById("domText");
  text.textContent = text.textContent === "This is a sample text to toggle." 
    ? "The text has been toggled!" 
    : "This is a sample text to toggle.";
}
