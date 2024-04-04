# Controle de Fluxo

Neste capítulo, vamos explorar o controle de fluxo em JavaScript, que nos permite controlar a execução do nosso código com base em condições específicas. Vamos aprender sobre estruturas de decisão e loops, fundamentais para o desenvolvimento de programas mais complexos.

## 4.1 Estruturas de Decisão

As estruturas de decisão permitem que o programa tome diferentes caminhos com base em condições avaliadas como verdadeiras ou falsas. As estruturas de decisão mais comuns em JavaScript são `if`, `else if` e `else`.

#### Exemplo de Uso do `if`:

```javascript
let age = 18;

if (age >= 18) {
    console.log('Você é maior de idade.');
}
```

#### Exemplo de Uso do `else if`:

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

## 4.2 Loops

Os loops permitem que você repita um bloco de código várias vezes até que uma condição seja atendida. Os loops mais comuns em JavaScript são `for`, `while` e `do...while`.

#### Exemplo de Uso do `for`:

```javascript
for (let i = 0; i < 5; i++) {
    console.log('Número:', i);
}
```

#### Exemplo de Uso do `while`:

```javascript
let counter = 0;

while (counter < 5) {
    console.log('Contador:', counter);
    counter++;
}
```

#### Exemplo de Uso do `do...while`:

```javascript
let number = 0;

do {
    console.log('Número:', number);
    number++;
} while (number < 5);
```

### 4.2.1 Interrupção e Continuação de Loops

Às vezes, pode ser necessário interromper um loop ou pular para a próxima iteração com base em uma condição específica. Para isso, usamos as palavras-chave `break` e `continue`.

#### Exemplo de Uso do `break`:

```javascript
for (let i = 0; i < 10; i++) {
    if (i === 5) {
        break; // Interrompe o loop quando i for igual a 5
    }
    console.log('Número:', i);
}
```

#### Exemplo de Uso do `continue`:

```javascript
for (let i = 0; i < 5; i++) {
    if (i === 2) {
        continue; // Pula para a próxima iteração quando i for igual a 2
    }
    console.log('Número:', i);
}
```

Neste capítulo, exploramos as estruturas de decisão e loops em JavaScript. Essas ferramentas são essenciais para controlar o fluxo de execução do nosso código e nos permitem criar programas cada vez mais dinâmicos. No próximo capítulo vamos conhecer os diversos tipos de loops disponíveis, desde o clássico loop "while" até o moderno "forEach", cada um oferece abordagens únicas para percorrer coleções de dados e executar ações repetidas que serão muito utilizados nos seus códigos em Javascript.