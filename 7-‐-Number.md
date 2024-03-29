# Métodos auxiliares para number
Conheça os principais métodos para utilizar com variáveis do tipo number.

## 1. **parseInt() e parseFloat()**
O método `parseInt()` converte uma string em um número inteiro, enquanto o método `parseFloat()` converte uma string em um número decimal. Ambas as funções tentarão analisar uma string e retornarão um número correspondente, ignorando caracteres não numéricos.

- **parseInt():** Converte uma string em um número inteiro. 
  ```javascript
  let num = parseInt("10"); //converte a string "10" para o número inteiro 10.
  // Saída: 10
  ```

- **parseFloat():** Converte uma string em um número decimal. Por exemplo:
  ```javascript
  let num = parseFloat("10.5"); //converte a string "10.5" para o número décimal 10.5.
  // Saída: 10.5
  ```

Ambas as funções tentarão analisar uma string e retornarão um número correspondente. Se a string começar com um número, será extraído o máximo possível de dígitos válidos e o restante será ignorado.

## 2. **toFixed()**
O método `toFixed()` é utilizado para arredondar algum valor numérico para número específico de casas decimais e retornar uma string representando o número arredondado.

```javascript
let num = 10.5678;
let rounded = num.toFixed(2); //retornará o número com 2 casas decimais (após o ponto)
// Saída: 10.57
```

## 3. **Math.abs()**
O método Math.abs() retorna o valor absoluto de um número, ou seja, o número sem sinal.

```javascript
let num = -10;
let absolute = Math.abs(num); //retornará o valor sem o sinal
// Saída: 10
```

## 4. **Math.round(), Math.floor() e Math.ceil()**
O método `Math.round()` arredonda um número para o inteiro mais próximo, `Math.floor()` arredonda um número para baixo para o inteiro mais próximo, enquanto `Math.ceil()` arredonda um número para cima para o inteiro mais próximo.

- **Math.round():** Arredonda um número para o inteiro mais próximo. 
  ```javascript
  let num = 10.4;
  let rounded = Math.round(num); //arredonda para o inteiro mais próximo
  // Saída: 10
  ```

- **Math.floor():** Arredonda um número para baixo para o inteiro mais próximo.
  ```javascript
  let num = 10.9;
  let rounded = Math.floor(num); //arredonda para o inteiro próximo para baixo
  // Saída: 10
  ```

- **Math.ceil():** Arredonda um número para cima para o inteiro mais próximo. 
  ```javascript
  let num = 10.1;
  let rounded = Math.ceil(num); //arredonda para o inteiro mais próximo para cima
  // Saída: 11
  ```

## 5. **Math.max() e Math.min()**
Os métodos `Math.max()` e `Math.min()` retornam, respectivamente, o maior e o menor número de uma lista de argumentos numéricos passados para eles.

- **Math.max():** Retorna o maior número de uma lista de valores.
  ```javascript
  let max = Math.max(10, 20, 30); //retorna o maior valor
  // Saída: 30
  ```

- **Math.min():** Retorna o menor número de uma lista de valores.
  ```javascript
  let min = Math.min(10, 20, 30); //retorna o menor valor
  // Saída: 10
  ```

## Operações numéricas 
O javascript permite que você faça operações matemáticas diretamente no navegador, sem a necessidade de um servidor.

Entre as operações que podem ser feitas, temos adição, subtração, multiplicação e divisão.

```javascript
// Adição
let som = 5 + 3;
console.log(sum); // Saída: 8

// Subtração
let diferenca = 10 - 4;
console.log(diferenca); // Isso irá imprimir 6 no console

// Multiplicação
let produto = 6 * 7;
console.log(produto); // Isso irá imprimir 42 no console

// Divisão
let quociente = 20 / 4;
console.log(quociente); // Isso irá imprimir 5 no console
```

Além das operações básicas, o JavaScript também suporta outras operações matemáticas mais avançadas, como exponenciação e resto da divisão. Por exemplo:

```javascript
// Exponenciação
let potencia = 2 ** 3;
console.log(potencia); // Isso irá imprimir 8 no console

// Resto da divisão
let resto = 10 % 3;
console.log(resto); // Isso irá imprimir 1 no console
```

Você também pode realizar operações matemáticas com variáveis.

```javascript
let x = 5;
let y = 3;

let resultado = x + y;
console.log(resultado); // Isso irá imprimir 8 no console
```

Além disso, o JavaScript possui funções embutidas que podem ser usadas para realizar operações matemáticas mais complexas. Por exemplo, a função `Math.sqrt()` pode ser usada para calcular a raiz quadrada de um número:

```javascript
let numero = 25;
let raizQuadrada = Math.sqrt(numero);
console.log(raizQuadrada); // Isso irá imprimir 5 no console
```

Estas são apenas algumas das muitas funções disponíveis em JavaScript para manipular variáveis do tipo number. 
Compreender essas funções e saber quando usá-las pode tornar seu código mais eficiente e legível. 
Experimente-as e explore outras para aprimorar suas habilidades de programação em JavaScript!
