EX-6 Design of a Standard Calculator

AIM:

To design a web application for a standard calculator with minimum five operations using JavaScript.

AIM:
To design a web application for a standard calculator with minimum of five operations using JavaScript.

DESIGN STEPS:

Step 1:
Clone the github repository.

Step 2:
Change settings.py file to allow request from all hosts.

Step 3:
Use CSS to create attractive colors.

Step 4:
Write a JavaScript program to implement five different operations.

Step 5:
Validate the HTML and CSS code.

Step 6:
Publish the website in Localhost.

PROGRAM :
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Calculator</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <main class="calculator">
    <div class="top"><h1>Calculator</h1><span class="solar"></span></div>
    <div class="screen">
      <div id="history"></div>
      <div id="display" aria-live="polite">0</div>
    </div>
    <div class="keys">
      <button class="clear" data-key="C">C</button>
      <button class="clear" data-key="DEL">DEL</button>
      <button class="op wide" data-key="/">÷</button>
      <button data-key="7">7</button><button data-key="8">8</button><button data-key="9">9</button>
      <button class="op" data-key="*">×</button>
      <button data-key="4">4</button><button data-key="5">5</button><button data-key="6">6</button>
      <button class="op" data-key="-">−</button>
      <button data-key="1">1</button><button data-key="2">2</button><button data-key="3">3</button>
      <button class="op" data-key="+">+</button>
      <button class="zero" data-key="0">0</button><button data-key=".">.</button>
      <button class="equals" data-key="=">=</button>
    </div>
  </main>
  <footer>Designed by SRIHARIVARSHAN</footer>
  <script src="script.js"></script>
</body>
</html>

OUTPUT:
<img width="1042" height="577" alt="Screenshot 2026-12-17 193605" src="https://github.com/user-attachments/assets/f512107c-9bb0-4b69-9f2d-744f45d42ebf" />


RESULT:
The program for designing a standard calculator using HTML, CSS, and JavaScript is executed successfully.
