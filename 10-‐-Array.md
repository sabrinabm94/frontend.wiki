# Métodos auxiliares para array

## 1. `push()`
O método `push()` adiciona um ou mais elementos ao final de um array e retorna o novo comprimento do array.

Exemplo:
```javascript
const numbers = [1, 2, 3];
numbers.push(4);
console.log(numbers); // Saída: [1, 2, 3, 4]
```

## 2. `pop()`
O método `pop()` remove o último elemento de um array e retorna esse elemento.

Exemplo:
```javascript
const numbers = [1, 2, 3, 4];
const lastNumber = numbers.pop();
console.log(lastNumber); // Saída: 4
console.log(numbers; // Saída: [1, 2, 3]
```

## 3. `shift()`
O método `shift()` remove o primeiro elemento de um array e retorna esse elemento.

Exemplo:
```javascript
const numbers = [1, 2, 3];
const firstNumber = numbers.shift();
console.log(fistNumber); // Saída: 1
console.log(numbers); // Saída: [2, 3]
```

## 4. `unshift()`

O método `unshift()` adiciona um ou mais elementos ao início de um array e retorna o novo comprimento do array.

Exemplo:
```javascript
const numeros = [2, 3];
numeros.unshift(1);
console.log(numeros); // Saída: [1, 2, 3]
```

## 5. `splice()`

O método `splice()` altera o conteúdo de um array, adicionando novos elementos enquanto remove elementos antigos.

Exemplo:
```javascript
const numeros = [1, 2, 3, 4, 5];
numeros.splice(2, 2, 'a', 'b');
console.log(numeros); // Saída: [1, 2, "a", "b", 5]
```

## 6. `concat()`

O método `concat()` combina dois ou mais arrays, retornando um novo array sem modificar os arrays originais.

Exemplo:
```javascript
const numeros1 = [1, 2];
const numeros2 = [3, 4];
const numerosConcatenados = numeros1.concat(numeros2);
console.log(numerosConcatenados); // Saída: [1, 2, 3, 4]
```

Estes são apenas alguns exemplos dos muitos métodos disponíveis para manipulação de arrays em JavaScript. Ao entender e utilizar esses métodos auxiliares, você poderá realizar uma variedade de tarefas de maneira eficiente e precisa em seus projetos JavaScript. Continue explorando e praticando para aprimorar suas habilidades de programação e aproveitar ao máximo o potencial dessa linguagem poderosa!