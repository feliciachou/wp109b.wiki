week11 <br>
https://www.w3schools.com/nodejs/nodejs_intro.asp <br> 
https://www.w3schools.com/nodejs/default.asp <br>
https://www.w3schools.com/html/html5_canvas.asp <br>
https://www.w3schools.com/html/html5_webstorage.asp <br>
https://www.w3schools.com/html/html5_webworkers.asp <br>
https://www.w3schools.com/html/html5_serversentevents.asp <br>
https://www.w3schools.com/bootstrap/default.asp <br>
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8">
    <style>
input { width:30px }      
    </style>
  </head>
  <body>
<script>
  function calculate() {
    var a = document.getElementById('a')
    var op = document.getElementById('op')
    var b = document.getElementById('b')
    var result = document.getElementById('result')
    result.innerText = eval(a.value + op.value + b.value)
  }
</script>    
    <input id="a" type="text" value="3"/>
    <select id="op">
      <option value="+">+</option>
      <option value="-">-</option>
      <option value="*" selected>*</option>
      <option value="/">/</option>
    </select>
<!--    <input id="op" type="text" value="*"/>-->
    <input id="b" type="text" value="5"/>
     = <label id="result"></label><br/><br/>
    <button onclick="calculate()">計算</button>
  </body>
</html>
```
```html
<!DOCTYPE html>
<html>
<head>
<script>
function showTime() {
    var today=new Date();
    var h=today.getHours();
    var m=today.getMinutes();
    var s=today.getSeconds();
    document.getElementById('time').innerHTML = h+":"+m+":"+s;
    setTimeout(showTime,1000);
}
</script>
</head>

<body onload="showTime()">

<div id="time"></div>

</body>
</html>
```
```html
<html>
<head>
<meta charset="UTF-8">
</head>
<body>
<div id="example-one" contenteditable="true">
<style scoped>
  #example-one { margin-bottom: 10px; }
  [contenteditable="true"] { padding: 10px; outline: 2px dashed #CCC; }
  [contenteditable="true"]:hover { outline: 2px dashed #0090D2; }
</style>
<p>
Everything contained within this div is editable in browsers that support <code>HTML5</code>. Go on, give it a try: click it and start typing.
</p>
</div>

<pre contenteditable="true">
var R = require("../source/R");

var x = rnorm(25, 5, 2);
C.log("x=%s\nmean(x)=%d sd(x)=%d", str(x), mean(x), sd(x,1));

var t = ttest(5.2, x, 2);
C.log("t=%j", t);

C.log("qnorm(0.5, 5, 2)="+qnorm(0.5, 5, 2));

C.log("qunif(0.5, 3, 5)="+qunif(0.5, 3, 5));

</pre>
</body>
</html>
```
source : ccccourse and w3schools