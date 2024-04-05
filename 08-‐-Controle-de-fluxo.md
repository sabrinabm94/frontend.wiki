# 8 - Controle de Fluxo

O controle de fluxo em JavaScript nos permite controlar a execução do nosso código com base em condições específicas. Vamos aprender sobre estruturas de decisão e loops, fundamentais para o desenvolvimento de programas mais complexos.

## 8.1 Estruturas de Decisão

As estruturas de decisão permitem que o programa tome diferentes caminhos com base em condições avaliadas como verdadeiras ou falsas. As estruturas de decisão mais comuns em JavaScript são `if`, `else if` e `else`.

### 8.1.1 If

```javascript
let age = 18;

if (age >= 18) {
    console.log('Você é maior de idade.');
}
```

### 8.1.2 Else if

```javascript
let time = 14;

if (time < 12) {
    console.log('Bom dia!');
} else if (time < 18) {
    console.log('Boa tarde!');
} else {
    console.log('Boa noite!');
}
```

## 8.2 Loops

Os loops permitem que você repita um bloco de código várias vezes até que uma condição seja atendida. Os loops mais comuns em JavaScript são `for`, `while` e `do...while`.

### 8.2.1 For

```javascript
for (let i = 0; i < 5; i++) {
    console.log('Número:', i);
}
```

### 8.2.2 While

```javascript
let counter = 0;

while (counter < 5) {
    console.log('Contador:', counter);
    counter++;
}
```

### 8.2.3 Do...while

```javascript
let number = 0;

do {
    console.log('Número:', number);
    number++;
} while (number < 5);
```

## 8.2.4 Interrupção e Continuação de Loops

Às vezes, pode ser necessário interromper um loop ou pular para a próxima iteração com base em uma condição específica. Para isso, usamos as palavras-chave `break`, `continue`, e até mesmo `return`, que é usado principalmente para sair de uma função, mas pode interromper a execução do loop se estiver dentro de uma função.

#### 8.2.4.1 Break

```javascript
for (let i = 0; i < 10; i++) {
    if (i === 5) {
        break; // Interrompe o loop quando i for igual a 5
    }
    console.log('Número:', i);
}
```

#### 8.2.4.2 Continue

```javascript
for (let i = 0; i < 5; i++) {
    if (i === 2) {
        continue; // Pula para a próxima iteração quando i for igual a 2
    }
    console.log('Número:', i);
}
```

#### 8.2.4.3 Return

```javascript
function findNumber(arr, target) {
    for (let i = 0; i < arr.length; i++) {
        if (arr[i] === target) {
            return i; // Retorna a posição do número no array e interrompe o loop
        }
    }
    return -1; // Retorna -1 se o número não for encontrado
}
```

Neste capítulo, exploramos as estruturas de decisão e loops em JavaScript, ferramentas essenciais para controlar o fluxo de execução do nosso código e criar programas cada vez mais dinâmicos. No próximo capítulo, vamos nos aprofundar nos diversos tipos de loops disponíveis, desde o clássico loop "while" até o moderno "forEach", cada um oferecendo abordagens únicas para percorrer coleções de dados e executar ações repetidas, ampliando ainda mais suas habilidades em JavaScript.