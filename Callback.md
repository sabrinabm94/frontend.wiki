# Callback
Permite executar uma função depois de uma ação, importante para entender o conceito de assincrono no js.
É utilizado para fazer encadeamento de ações no código, onde uma só pode iniciar quando outra for finalizada.

```js
function print(number) {
console.log("The number is " + number);
}

function firstOperation(a, b) {
print(a + b); //caso a operação demorasse, iria ocorrer a função print da mesma forma (sincrona)
}

function secondOperation(a, b, cb) {
cb(a * b); //aqui o print ocorreria somente após o cálculo ter sido finalizado (assincrona)
}

firstOperation(1, 1);
secondOperation(2, 2, print);
```