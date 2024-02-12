É uma linguagem de programação de alto nível que auxilia na criação de páginas web junto com o html e css.
Possui tipagem dinâmica e fraca, case sensitive com uso opcional de ;
É considerada multiparadigma (Orientação a objetos, imperativo e funcional).

Exemplo de tipagem fraca e dinâmica
```js
let one = 1;
console.log(one);
//1

one = "one";
console.log(one);
//one
```

Exemplo de case sensitive
```js
console.log(one);
console.Log(one); //Uncaght TypeError

function myFunction() {
console.log("A great function");
}

myFunction();
//A great function

MyFunction();
//Uncaught ReferenceError: MyFunction is not defined
```

## Para que serve ?
É usada para manipular o html, alterando estilos, sua estrutura e criando ou alterando eventos.
Pode ser usada no backend com o node.js

# Referências
https://www.youtube.com/watch?v=TkD0QMyBa28&list=PLnDvRpP8BneysKU8KivhnrVaKpILD3gZ6