# 7 - Operadores em Javascript

Agora vamos explorar os operadores essenciais do JavaScript: aritméticos, de comparação e lógicos. Os aritméticos realizam operações como adição, subtração, multiplicação e divisão. Os de comparação comparam valores, retornando verdadeiro ou falso. E os lógicos combinam expressões condicionais para tomada de decisões. 

## 7.1 Operadores Aritméticos

Os operadores aritméticos são utilizados para realizar operações matemáticas em JavaScript, como adição, subtração, multiplicação, divisão e módulo.

#### Exemplos de Uso:

```javascript
let x = 10;
let y = 5;

let sum = x + y;
let sub = x - y;
let multi = x * y;
let div = x / y;
let rest = x % y;
```

## 7.2 Operadores de Atribuição

Os operadores de atribuição são usados para atribuir valores a variáveis, incluindo operadores abreviados que combinam atribuição com operações aritméticas.

#### Exemplos de Uso:

```javascript
let x = 10;
x += 5; // x agora é igual a 15 (x = x + 5)
```

## 7.3 Operadores de Comparação

Os operadores de comparação são usados para comparar valores, retornando verdadeiro ou falso.

#### Exemplos de Uso:

```javascript
let age = 18;

console.log(age == 18);
console.log(age === '18');
console.log(age != 18);
console.log(age < 20);
```

## 7.4 Operadores Lógicos

Os operadores lógicos são utilizados para combinar expressões condicionais.

#### Exemplos de Uso:

```javascript
let temperature = 25;
let humidity = 70;

if (temperature > 20 && humidity < 80) {
    console.log('Condições ideais.');
}
```

Aqui vimos como explorar os operadores fundamentais em JavaScript, cruciais para realizar cálculos, comparar valores e controlar o fluxo do programa. No próximo capítulo, abordaremos o controle de fluxo em JavaScript, que engloba estruturas de decisão, loops, interrupção e continuação de loops