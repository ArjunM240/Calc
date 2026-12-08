# Ex.06 Design of a Standard Calculator
## Date:08/12/2026

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :

```
open html

<html>
    <head>
        <title>Calculate</title>
        <link rel="stylesheet" href="open.css">
    </head>
   <body>
    <div class="container">
    <input type="text" id="t1" disabled>
    <br><br>
    <button class="ac" onclick="AC()">AC</button>
    <button onclick="AppendNumber('1')">1</button>
    <button onclick="AppendNumber('2')">2</button>
    <button onclick="AppendOperator('/')">/</button>
    <br><br>
    <button onclick="AppendNumber('3')">3</button>
    <button onclick="AppendNumber('4')">4</button>
    <button onclick="AppendNumber('5')">5</button>
    <button onclick="AppendOperator('*')">*</button>
    <br><br>
    <button onclick="AppendNumber('6')">6</button>
    <button onclick="AppendNumber('7')">7</button>
    <button onclick="AppendNumber('8')">8</button>
    <button onclick="AppendOperator('-')">-</button>
    <br><br>
    <button onclick="AppendNumber('9')">9</button>
    <button onclick="AppendNumber('0')">0</button>
    <button onclick="Calculate()">=</button>
    <button onclick="AppendOperator('+')">+</button>
    </div>
    <script>
        function AppendNumber(num)
        {
            document.getElementById("t1").value+=num;
        }
        function AppendOperator(op)
        {
            document.getElementById("t1").value+=op;
        }
        function AC()
        {
                document.getElementById("t1").value=""
        }
        function Calculate()
        {
            document.getElementById("t1").value=eval(document.getElementById("t1").value);
        }
    </script>
   </body> 
</html>

open css


body {
    background-color: lightblue;
    font-family: Arial;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
}

.container {
    background-color: rgb(252, 100, 12);
    padding: 20px;
    border-radius: 10px;
    text-align: center;
    box-shadow: 2px 2px 10px gray;
}

#t1 {
    width: 230px;
    height: 40px;
    font-size: 22px;
    text-align: right;
    margin-bottom: 10px;
    border: 1px solid rgb(147, 236, 4);
    border-radius: 5px;
}

button {
    width: 50px;
    height: 45px;
    margin: 3px;
    font-size: 18px;
    background-color: lightgray;
    border: none;
    border-radius: 5px;
    cursor: pointer;
}

button:hover {
    background-color: rgb(12, 86, 115);
}

.ac {
    background-color: lightcoral;
}

button[onclick="Calculate()"] {
    background-color: lightgreen;
}
```

## OUTPUT:

![alt text](image-2.png)

![alt text](image-1.png)

## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
