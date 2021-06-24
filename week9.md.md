## WEEK 9 
```js
function df(f, x) {
  var dx = 0.001;
  var dy = f(x+dx) - f(x);
return dy/dx;

function square(x){
  return x*x;
}

console.log('df(x^2,2)='+df(square,2));
console.log('df(x^2,2)='+df(function(x){ return x*x; );
console.log('df(sin(x),pi/4)='+df(Math.sin,3.14159/4));
```

```js
function integral(f, a, b) {
  var dx = 0.001;
  var area = 0.0;
  for (var x=a; x<b; x=x+dx) {
    area = area + f(x)*dx;
  }
  return area ; 
}

function square(x){
  return x*x;
}

console.log('integral(x^2,0.1)='+integral(square,0.1));
console.log('integral(sin(x),0,pi)='+integral(Math.sin,0,3.14159));

```
```js
function each(a,f){
  for (var x in a) {
    f(a[i]);
  }
}

each([1,2,3,4,5,6,7,8], console.log);

```

https://l.facebook.com/l.php?u=http%3A%2F%2Fprogrammermedia.org%2Froot%2F%25E9%2599%25B3%25E9%258D%25BE%25E8%25AA%25A0%2F%25E6%259B%25B8%25E7%25B1%258D%2FJavaScript%2F%25E5%259F%25BA%25E7%25A4%258E%2Fobject.md%3Ffbclid%3DIwAR1Rt7cNtDAF5e-u9tTyONfvTsrAxaa4tqjgHVkgcar--jqSjG7wOvVIoOo&h=AT1IrvbrDHyFpns6HOw5ikOVF44PkXiV7AhWUdfOnaWgfJmDumG3oGfcjtBLEOQRX1x-6XhFDede_3_SzC-ABWLbSX6srqj8SfPARyM9ZaOlsI2mNint77GLjQ6a7HBLVCNV&__tn__=-UK-R&c[0]=AT1qigAxV4wSnJrekrRq0yoL1SyOkoUmfu4z7NQEUAYEXy3ob65edSlV17xHKOlWNPJ9GPHyunm3KBQvPDtXicjsgEq54go6oBEHIOy-xOCyJnFPbHOx3hfvB5sYH1Kc3cgwwPOO0jo0oIRcBNJDH2hOVRNgLDUrn5Cbrt4YmlFMUn-Q_vzPQZ3hdxCYEBRNrRnAMCI09ZbVHRhn


https://www.w3schools.com/js/js_arrays.asp <br> 
https://www.w3schools.com/js/js_array_methods.asp <br> 
https://www.w3schools.com/js/js_array_sort.asp  <br> 
https://www.w3schools.com/js/js_array_iteration.asp  <br> 
https://www.w3schools.com/js/js_array_const.asp <br> 
https://www.w3schools.com/js/js_functions.asp <br>
https://www.w3schools.com/js/js_function_definition.asp <br> 
https://www.w3schools.com/js/js_function_parameters.asp <br> 
https://www.w3schools.com/js/js_function_invocation.asp <br> 
https://www.w3schools.com/js/js_function_call.asp <br> 
https://www.w3schools.com/js/js_function_apply.asp <br> 
https://www.w3schools.com/js/js_function_closures.asp <br> 


source:ccccourse and w3schools
