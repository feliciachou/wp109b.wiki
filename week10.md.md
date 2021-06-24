``` js
class animal{
    constructor(name){
        this.name=name
    }
    say(){}
}

class dog extends animal{
    constructor(){
        super('Dog')
    }
    say(){console.log(this.name,'Woof Woof')}
}
class cat extends animal{
    constructor(){
        super('Cat')
    }
    say(){console.log(this.name,'Miao Miao')}
}
class bird extends animal{
    constructor(){
        super('Bird')
    }
    say(){console.log(this.name,'Chit Chat')}
}
class cow extends animal{
    constructor(){
        super('Cow')
    }
    say(){console.log(this.name,'Moo Moo')}
}


var a = new dog()
var b = new cat()
var c = new bird()
var d = new cow()

var animallist=[a,b,c,d]

for(var x of animallist){
    x.say()
}
```
https://github.com/feliciachou/wp109b/commit/b01a32af0f4793c6c2ecde50ad9e9accfd9c9c48

```js
var circle = {
  r:3, 
  area:function() {
    return 3.14*this.r*this.r;
  }
}

console.log("circle.r=", circle.r);

console.log("circle.area()=", circle.area());

```
```js
var circle = {
  r:3, 
  area:function() {
    return 3.14*this.r*this.r;
  }
}

console.log("circle.r=", circle.r);

console.log("circle.area()=", circle.area());

```
```js
class Circle {
  constructor(r) {
    this.r = r
  }
  area() {
    return 3.14*this.r*this.r;
  }
}

var c1 = new Circle(1)
console.log("c1.r=", c1.r);
console.log("c1.area()=", c1.area());
var c2 = new Circle(2)
console.log("c2.area()=", c2.area());
```
```js
class Circle {
  constructor(r) {
    this.r = r
  }
  setRadius(r) {
    this.r = r
    return this
  }
  area() {
    return 3.14*this.r*this.r;
  }
}

var c1 = new Circle(1)
console.log("c1.r=", c1.r);
console.log("c1.area()=", c1.area());
var c2 = new Circle(2)
console.log("c2.area()=", c2.area());
console.log("c2.setRadius(3).area()=", c2.setRadius(3).area());
console.log("c2.area()=", c2.area());
console.log("c2.setRadius(6).setRadius(7).area()=", c2.setRadius(6).setRadius(7).area());
```
source : ccccourse 