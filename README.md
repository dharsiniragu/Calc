# Ex.06 Design of a Standard Calculator
## Date:05.12.2026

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
<html>
<head>
    <link rel="stylesheet" href="style.css">
    <title>CALCULATOR</title>
</head>
<body>
    <div class="container">
        <h1>CALCULATOR</h1>
        <h2>DHARSINI-26005256</h2>
        <div class="CALCULATOR">
            <input type="text" name="screen" id="t1" disabled>
            <table>
                <tr>
                    <td><button onclick="AppendOperator('>')">></button></td> 
                    <td><button onclick="AppendOperator('<')"><</button></td>
                    <td><button onclick="AC()">c</button></td>
                    <td><button onclick="AppendOperator('%')">%</button></td>
                </tr>
                  <tr>
                    <td><button onclick="AppendNumber('7')">7</button></td>
                    <td><button onclick="AppendNumber('8')">8</button></td>
                    <td><button onclick="AppendNumber('9')">9</button></td>
                    <td><button onclick="AppendOperator('x')">x</button></td>
                </tr>
                  <tr>
                    <td><button onclick="AppendNumber('4')">4</button></td>
                    <td><button onclick="AppendNumber('5')">5</button></td>
                    <td><button onclick="AppendNumber('6')">6</button></td>
                    <td><button onclick="AppendOperator('-')">-</button></td>
                </tr>
                 <tr>
                    <td><button onclick="AppendNumber('1')">1</button></td>
                    <td><button onclick="AppendNumber('2')">2</button></td>
                    <td><button onclick="AppendNumber('3')">3</button></td>
                    <td><button onclick="AppendOperator('+')">+</button></td>
                </tr>
                 <tr>
                    <td><button onclick="AppendNumber('0')">0</button></td>
                    <td><button onclick="AppendOperator('-')">-</button></td>
                    <td><button onclick="AppendOperator('/')">/</button></td>
                    <td><button onclick="result()">=</button></td>
                </tr>
                </table>
                </div>
                </div>
                </body>
                <script src ="index.js"></script>
                </html>
 css
 *
{
    margin: 5px;
    padding: 8px;
    box-sizing:border-box;

}
body
{
    font-family: 'Franklin Gothic Medium', 'Arial Narrow', Arial, sans-serif;
    background:linear-gradient(grey,black);
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;   
}

.calculator{
    width: 300px;
    padding: 20px;
    background:darkgrey;
    border-radius: 20px;
    box-shadow: 10px;
    
}
h2
{
    text-align: center;
    color:white;
    margin-bottom:10px;

}
button
{
    cursor: pointer;
    font-size:30px;
    border-radius: 10px;
    background:navy;
    color:white;
}               
                

```
## OUTPUT:
![alt text](<Screenshot (43).png>)
## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
