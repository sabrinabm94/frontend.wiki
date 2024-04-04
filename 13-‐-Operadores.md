# 13 - Operadores

Agora vamos explorar os operadores essenciais do JavaScript, incluindo os aritméticos, de comparação e lógicos. Os operadores aritméticos são utilizados para realizar operações matemáticas, como adição, subtração, multiplicação e divisão. Já os operadores de comparação são empregados para comparar valores e determinar a relação entre eles, retornando verdadeiro ou falso. Por fim, os operadores lógicos são usados para combinar expressões condicionais e tomar decisões com base em múltiplas condições. Prepare-se para explorar a potência desses operadores e como utilizá-los de forma eficaz em seus projetos JavaScript!

## 3.1 Operadores Aritméticos

Os operadores aritméticos são utilizados para realizar operações matemáticas em JavaScript. Alguns dos operadores mais comuns incluem:

- **Adição (+)**: Adiciona dois valores.
- **Subtração (-)**: Subtrai um valor de outro.
- **Multiplicação (\*)**: Multiplica dois valores.
- **Divisão (/)**: Divide um valor pelo outro.
- **Módulo (%)**: Retorna o resto da divisão entre dois valores.

#### Exemplos de Uso:

```javascript
let x = 10;
let y = 5;

let sum = x + y; // 10 + 5 = 15
let sub = x - y; // 10 - 5 = 5
let multi = x * y; // 10 * 5 = 50
let div = x / y; // 10 / 5 = 2
let rest = x % y; // Resto da divisão de 10 por 5 = 0
```

## 3.2 Operadores de Atribuição

Os operadores de atribuição são usados para atribuir valores a variáveis. Além do operador de atribuição básico (=), existem operadores abreviados que combinam atribuição com operações aritméticas.

- **Atribuição simples (=)**: Atribui um valor a uma variável.
- **Operadores de atribuição abreviados**: Exemplos incluem `+=`, `-=`, `*=`, `/=`, que realizam a operação aritmética indicada e atribuem o resultado à variável.

#### Exemplos de Uso:

```javascript
let x = 10;
x += 5; // x agora é igual a 15 (x = x + 5)
```

## 3.3 Operadores de Comparação

Os operadores de comparação são usados para comparar valores. Eles retornam verdadeiro (`true`) ou falso (`false`) dependendo do resultado da comparação.

- **Igualdade (==)**: Verifica se dois valores são iguais.
- **Igualdade estrita (===)**: Verifica se dois valores são iguais e do mesmo tipo de dado.
- **Diferente (!= ou !==)**: Verifica se dois valores são diferentes.
- **Maior que (>), Menor que (<)**: Verifica se um valor é maior ou menor que outro.
- **Maior ou igual que (>=), Menor ou igual que (<=)**: Verifica se um valor é maior ou igual, ou menor ou igual, a outro.

#### Exemplos de Uso:

```javascript
let age = 18;

console.log(age == 18); // true
console.log(age === '18'); // false (diferentes tipos de dados)
console.log(age != 18); // false
console.log(age < 20); // true
```

### 3.4 Operadores Lógicos

Os operadores lógicos são utilizados para combinar duas ou mais expressões condicionais.

- **E lógico (&&)**: Retorna verdadeiro se todas as expressões forem verdadeiras.
- **OU lógico (||)**: Retorna verdadeiro se pelo menos uma das expressões for verdadeira.
- **Negação lógica (!)**: Inverte o valor de verdadeiro para falso e vice-versa.

#### Exemplos de Uso:

```javascript
let temperature = 25;
let humidity = 70;

if (temperature > 20 && humidity < 80) {
    console.log('Condições ideais.');
}
```

Neste capítulo, exploramos os operadores fundamentais em JavaScript. Eles são cruciais para realizar cálculos, comparar valores e controlar o fluxo do programa. Pratique esses conceitos com os exemplos fornecidos e experimente criar suas próprias expressões usando os operadores que aprendemos.