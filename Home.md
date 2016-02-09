Welcome to the myfirstweb wiki!
<html>
<head>
<title>HTML Calculator</title>
<link rel="stylesheet" type="text/css" href="style.css">
</head>
<header> 
<h1 id="header">HTML Calculator</h1>
</header>
<body bgcolor= "#000000" text= "gold">
Field1: <input type="text" id="field1" value=""><br>
Field2: <input type="text" id="field2"><br><br>
<button onclick="myFunction()">Copy Text</button><br><br>
<aside><br>
<form name="calculator" >
<input type="button" value="1" onClick="document.calculator.ans.value+='1'">
<input type="button" value="2" onClick="document.calculator.ans.value+='2'">
<input type="button" value="3" onClick="document.calculator.ans.value+='3'">
<input type="button" value="+" onClick="document.calculator.ans.value+='+'"><br><br>
 
<input type="button" value="4" onClick="document.calculator.ans.value+='4'">
<input type="button" value="5" onClick="document.calculator.ans.value+='5'">
<input type="button" value="6" onClick="document.calculator.ans.value+='6'">
<input type="button" value="-" onClick="document.calculator.ans.value+='-'"><br><br>
 
<input type="button" value="7" onClick="document.calculator.ans.value+='7'">
<input type="button" value="8" onClick="document.calculator.ans.value+='8'">
<input type="button" value="9" onClick="document.calculator.ans.value+='9'">
<input type="button" value="*" onClick="document.calculator.ans.value+='*'"><br><br>
<input type="button" value="/" onClick="document.calculator.ans.value+='/'">
 
<input type="button" value="0" onClick="document.calculator.ans.value+='0'">
<input type="reset" value="Reset">
<input type="button" value="=" onClick="document.calculator.ans.value=eval(document.calculator.ans.value)"><br><br>
<br>Solution is <input type="textfield" name="ans" value="">
</form>
</aside>
 <script>
function myFunction() {
    document.getElementById("field2").value = document.getElementById("field1").value;
}</script>
</body>
</html>