## This

O valor do this é determinado pelo contexto onde a função é chamada

```jsx
// this num arquivo global se refere ao Window
document.write(this);  //[object Window]

// this dentro de um objeto se refere ao objeto
var object = {
    func: function() {
        return this;  //[object Object]
    }
};
document.write(object.func()); 

// this dentro de vários objetos se refere ao objeto pai mais próximo
var father = {
    name: "father",
    child: {
        name: "child",
        func: function() {
            return this.name; //[object Child]
        }
    }            
}

document.write(father.child.func()); 
```

Para evitar confusões com o this, é indicado salvar seu valor numa variável e utilizar essa para evitar perder seu valor pelo contexto

```jsx
var self = this; // guardando o valor de this
loop: function() {
    this.friends.forEach(function(friend) {
        console.log(self.name + ' knows ' + friend);
    });
}
```

## Currying

É a técnica de pegar uma função com vários parâmetros e quebrar em várias funções com um único parâmetro.

```jsx
var add = function(x, y) {
   return x + y;
};

add(1, 2) // 3
```

```jsx
var add = function(x) {
    return function(y) {
        return x + y;
    };
};

add(1)(2); // 3
```

```jsx
const greeting = greet => name => greet + ' ' + name;
const hello = greeting('Hello');

hello('World'); // Hello World
hello('Matheus'); // Hello Matheus
```

## Compose

É a técnica de criar funções pequenas para que a partir dessas possam ser geradas outras mais complexas facilitando o reuso.

```jsx
// ES5
var compose = function(f, g) {
    return function(x) {
        return f(g(x));
    };
};

var toUpperCase = function(x) {
    return x.toUpperCase();
};

var exclaim = function(x) {
    return x + '!';
};

var angry = compose(toUpperCase, exclaim);

angry('ahhh'); // AHHH!

// ES6
const compose = (f, g) => x => f(g(x));
const toUpperCase = x => x.toUpperCase();
const exclaim = x => x + '!';

const angry = compose(toUpperCase, exclaim);

angry('ahhh'); // AHHH!
```

[[TUDO que você deve estudar de JavaScript antes do React - YouTube](https://www.youtube.com/watch?v=37SwqREHRGI)](https://www.youtube.com/watch?v=37SwqREHRGI)