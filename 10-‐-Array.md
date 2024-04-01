# Métodos auxiliares para array
Ao trabalhar com arrays em JavaScript, frequentemente nos deparamos com a necessidade de realizar operações como adicionar, remover e modificar elementos. Felizmente, JavaScript oferece uma variedade de métodos auxiliares que facilitam essas tarefas, tornando o código mais conciso e legível. 
Neste capítulo, exploraremos alguns dos principais métodos auxiliares para arrays, como `push()`, `pop()`, `shift()`, `unshift()`, `splice()` e `concat()`, fornecendo exemplos claros e explicativos de como utilizá-los efetivamente em seus projetos JavaScript. Compreender esses métodos é fundamental para melhorar sua produtividade e habilidades de programação em JavaScript. 

## 1. `push()`
O método `push()` adiciona um ou mais elementos ao final de um array e retorna o novo comprimento do array.

```javascript
const numbers = [1, 2, 3];
numbers.push(4);
console.log(numbers); // Saída: [1, 2, 3, 4]
```

## 2. `pop()`
O método `pop()` remove o último elemento de um array e retorna esse elemento.

```javascript
const numbers = [1, 2, 3, 4];
const lastNumber = numbers.pop();
console.log(lastNumber); // Saída: 4
console.log(numbers); // Saída: [1, 2, 3]
```

## 3. `shift()`
O método `shift()` remove o primeiro elemento de um array e retorna esse elemento.

```javascript
const numbers = [1, 2, 3];
const firstNumber = numbers.shift();
console.log(firstNumber); // Saída: 1
console.log(numbers); // Saída: [2, 3]
```

## 4. `unshift()`
O método `unshift()` adiciona um ou mais elementos ao início de um array e retorna o novo comprimento do array.

```javascript
const numbers = [2, 3];
numbers.unshift(1);
console.log(numbers); // Saída: [1, 2, 3]
```

## 5. `splice()`
O método `splice()` altera o conteúdo de um array, adicionando novos elementos enquanto remove elementos antigos.

```javascript
const numbers = [1, 2, 3, 4, 5];
numbers.splice(2, 2, 'a', 'b');
console.log(numbers); // Saída: [1, 2, "a", "b", 5]
```

## 6. `concat()`
O método `concat()` combina dois ou mais arrays, retornando um novo array sem modificar os arrays originais.

```javascript
const numberOne = [1, 2];
const numberTwo = [3, 4];
const numbersTogether = numberOne.concat(numberTwo);
console.log(numbersTogether); // Saída: [1, 2, 3, 4]
```

Ao entender e utilizar esses métodos auxiliares, você poderá realizar uma variedade de tarefas de maneira rápida e precisa em seus projetos JavaScript.