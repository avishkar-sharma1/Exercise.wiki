<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0"
<title>Calculator</title>
<style>
    body{
        font-family:Arial, sans-serif;
    }
#calculator{
    width: 300px;
    margin: 0 auto;
    padding: 20px;
    border: 1px solid #ccc;
    box-shadow: 0 0 10px rgba(0,0,0,0.2);
    border-radius: 5px;
    background-color: white;
}
#output {
    margin-bottom: 10px;
    padding: 10px;
    border: 1px solid #ccc;
    background-color:white;
    text-align: right;
}
button {
    width: 50px;
    height: 50px;
    font-size: 20px;
    margin: 5px;
    cursor: pointer;
}
</style>    
</head>    
  <body>  
    <div id="calculator">
      <div id="output">0</div>
      <button onclick="clearOutput()">C</button>
      <button onclick="appendToOutput('7')">7</button>
      <button onclick="appendToOutput('8')">8</button>
      <button onclick="appendToOutput('9')">9</button>
      <button onclick="appendToOutput('/')">/</button>
      <button onclick="appendToOutput('4')">4</button>
      <button onclick="appendToOutput('5')">5</button>
      <button onclick="appendToOutput('6')">6</button>
      <button onclick="appendToOutput('*')">*</button>
      <button onclick="appendToOutput('1')">1</button>
      <button onclick="appendToOutput('2')">2</button>
      <button onclick="appendToOutput('3')">3</button>
      <button onclick="appendToOutput('-')">-</button>
      <button onclick="appendToOutput('0')">0</button>
      <button onclick="appendToOutput('.')">.</button>
      <button onclick="calculateResult()">=</button>
      <button onclick="appendToOutput('+')">+</button>
</div>
<script>
    let output = document.getElementById("output");
    function appendToOutput(value) {
        output.textContent += value;

    }
    function clearOutput() {
        output.textContent = "";

    }
    function calculateResult() {
        try {
            output.textContent = eval(output.textContent);

        } catch (error) {
            output.textContent ="Error";
        }
    }
</script>
</body>
</html>