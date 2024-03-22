# Variáveis
No JavaScript, variáveis são elementos fundamentais para armazenar e manipular dados durante a execução de um programa. 

Elas são usadas para armazenar valores que podem ser posteriormente acessados e modificados ao longo do tempo. 

## Declaração de Variáveis

Em JavaScript, variáveis são declaradas utilizando as palavras-chave `var`, `let` ou `const`, seguidas pelo nome da variável. 

```javascript
var age = 30; // Declaração de uma variável 'age' com o valor 30 usando 'var'
let name = "João"; // Declaração de uma variável 'name' com o valor "João" usando 'let'
const PI = 3.14; // Declaração de uma constante 'PI' com o valor 3.14 usando 'const'
```

### Diferenças entre as formas de declarar variáveis
Em JavaScript, `const`, `let` e `var` podem ser usados para declarar variáveis, mas têm escopos e comportamentos ligeiramente diferentes.

**`var`**:
   - **Escopo de Função**: Variáveis declaradas com `var` têm escopo de função ou escopo global, o que significa que podem ser acessadas em qualquer lugar dentro da função em que foram declaradas ou no escopo global, caso tenham sido declaradas dessa forma.

   - **Hoisting**: Variáveis declaradas com `var` são "hoisted" (içadas) para o topo do seu escopo, o que significa que podem ser acessadas antes mesmo de serem declaradas. OBS: veremos mais sobre o `hoisted` nos próximos capítulos.

   - **Reatribuição e Re-declaração**: Variáveis `var` podem ser reatribuídas e redeclaradas dentro do mesmo escopo podendo ter alterações dinâmicas de valores e tipos.
   
   ```javascript
   var y = 1;
   function varSample() {
       if (true) {
           var x = 10;
       }
       x = x + y;
       console.log(x); // 11
       console.log(y); // 1

      var x = 3;
      console.log(x) // 3;
   }
   varSample();
   ```

**`let`**:
   - **Escopo de Bloco**: Variáveis declaradas com `let` têm escopo de bloco, o que significa que só podem ser acessadas dentro do bloco em que foram declaradas.

   - **Hoisting Limitado**: Variáveis `let` são hoisted apenas para o início do seu bloco, o que significa que não podem ser acessadas antes da declaração.

   - **Reatribuição, mas não Re-declaração**: Variáveis `let` podem ser reatribuídas, mas não podem ser redeclaradas no mesmo escopo.
   
   ```javascript
   function letSample() {
       if (true) {
           let y = 20;
           console.log(y); // 20
       }

       console.log(y); // ReferenceError: y is not defined
   }
   letSample();
   ```

**`const`**:
   - **Constantes**: Variáveis declaradas com `const` são constantes, ou seja, uma vez atribuído um valor, este valor não pode ser alterado.

   - **Escopo de Bloco**: Assim como `let`, `const` tem escopo de bloco.

   - **Hoisting Limitado**: `const` também é hoisted para o início do seu bloco, mas não pode ser acessado antes da declaração.

   - **Não Reatribuível e Não Re-declarável**: Variáveis `const` não podem ser reatribuídas nem redeclaradas no mesmo escopo.
   
   ```javascript
   function constSample() {
       const z = 30;
       console.log(z); // 30
       z = 40; // TypeError: Assignment to constant variable
       const z = 0; // Identifier 'z' has already been declared
   }
   constSample();
   ```

Em resumo, enquanto `var` tem escopo de função, `let` e `const` têm escopo de bloco. 
`var` permite redeclaração e reatribuição, `let` permite reatribuição, mas não redeclaração, e `const` não permite nem reatribuição nem redeclaração. 

Recomenda-se o uso de `const` sempre que possível, pois isso torna o código mais seguro e legível, reservando `let` para casos em que a reatribuição é necessária e evitando o uso de `var` devido aos seus comportamentos menos previsíveis.


## Tipos de Variáveis

JavaScript é uma linguagem de tipagem dinâmica, o que significa que o tipo de uma variável é determinado automaticamente com base no valor atribuído a ela. Abaixo estão os principais tipos de variáveis em JavaScript:

1. **Number (Número)**: Armazena valores numéricos, inteiros ou de ponto flutuante.
   ```javascript
   let idade = 30;
   let preco = 19.99;
   ```

2. **String (Texto)**: Armazena sequências de caracteres, delimitadas por aspas simples ou duplas.
   ```javascript
   let nome = "João";
   let mensagem = 'Olá, mundo!';
   ```

3. **Boolean (Booleano)**: Armazena valores verdadeiros ou falsos.
   ```javascript
   let maiorDeIdade = true;
   let temContaBancaria = false;
   ```

4. **Array (Matriz)**: Armazena coleções ordenadas de valores, acessíveis por meio de índices.
   ```javascript
   let numeros = [1, 2, 3, 4, 5];
   let cores = ['vermelho', 'verde', 'azul'];
   ```

5. **Object (Objeto)**: Armazena coleções de pares chave-valor, representando propriedades e seus valores.
   ```javascript
   let pessoa = {
       nome: 'João',
       idade: 30,
       casado: false
   };
   ```

6. **Undefined**: Indica que uma variável foi declarada, mas ainda não foi atribuída com um valor.
   ```javascript
   let endereco;
   ```

7. **Null**: Indica a ausência de valor.
   ```javascript
   let carro = null;
   ```

### Exemplos Explicativos

Vamos ver alguns exemplos que demonstram como as variáveis podem ser usadas em JavaScript:

```javascript
// Exemplo de uso de variáveis numéricas
let precoProduto = 29.99;
let quantidade = 3;
let total = precoProduto * quantidade;

// Exemplo de uso de variáveis de texto
let saudacao = "Olá";
let nomeVisitante = "Maria";
let mensagem = saudacao + ", " + nomeVisitante + "! Bem-vindo(a) ao nosso site.";

// Exemplo de uso de variáveis booleanas
let usuarioLogado = true;
let temPermissao = false;

// Exemplo de uso de arrays
let frutas = ['maçã', 'banana', 'laranja'];
let primeiraFruta = frutas[0];

// Exemplo de uso de objetos
let pessoa = {
    nome: 'João',
    idade: 30,
    casado: false
};
let nomePessoa = pessoa.nome;
let idadePessoa = pessoa.idade;

// Exemplo de uso de variáveis undefined e null
let endereco;
let carro = null;
```

Estes são apenas alguns exemplos que ilustram a variedade de tipos de variáveis e como elas podem ser utilizadas em JavaScript para armazenar e manipular dados. Variáveis desempenham um papel fundamental na programação em JavaScript, permitindo aos desenvolvedores criar programas dinâmicos e interativos.