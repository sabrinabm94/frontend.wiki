# 11 - DOM - Document Object Model
Neste capítulo, vamos explorar o Document Object Model (DOM) em JavaScript, um dos conceitos fundamentais para a criação de páginas web dinâmicas e interativas. Ao final deste capítulo, você terá uma compreensão básica do DOM e será capaz de manipular elementos HTML em suas páginas web utilizando JavaScript, mesmo que seja um iniciante em programação.

## 11.1 O que é o DOM?

O DOM, ou Modelo de Objeto de Documento, é uma estrutura em árvore que representa todos os elementos HTML de uma página web. Cada elemento HTML na página é visto como um nó no DOM, proporcionando uma maneira de acessar e manipular dinamicamente o conteúdo, a estrutura e o estilo da página usando JavaScript. Em outras palavras, o DOM fornece uma interface de programação para o HTML, permitindo que desenvolvedores web criem interatividade e dinamismo em suas páginas através da manipulação dos elementos HTML utilizando JavaScript.

## 11.2 Hierarquia do DOM

No DOM, os elementos HTML são organizados em uma estrutura hierárquica, onde cada elemento é um nó na árvore do DOM. O nó raiz é o próprio documento HTML, e os nós filhos são os elementos HTML contidos dentro do documento.

```html
<!DOCTYPE html>
<html>
<head>
    <title>Exemplo de DOM</title>
</head>
<body>
    <div id="container">
        <h1>Título</h1>
        <p>Parágrafo</p>
    </div>
</body>
</html>
```

No exemplo acima, o nó raiz é o elemento `<html>`, e seus nós filhos são `<head>` e `<body>`. O nó `<body>` possui dois nós filhos, `<div id="container">` e `<h1>`.

## 11.3. Seleção de elementos

Para selecionar elementos do DOM em JavaScript, podemos usar métodos como `getElementById`, `getElementsByClassName`, `getElementsByTagName`, `querySelector` e `querySelectorAll`.

```javascript
// Selecionar elemento por ID
let container = document.getElementById("container");
console.log(container);
```
E aqui vemos o resultado da seleção do `id container` do nosso arquivo index.html:

<img width="1035" alt="Captura de Tela 2024-04-06 às 10 14 34" src="https://github.com/sabrinabm94/javascript/assets/17547039/603c144c-17c6-4e4b-90fe-106de86cb75c">

```javascript
// Selecionar elementos por classe
let paragraphs = document.getElementsByClassName("paragraph");
console.log(paragraphs);
```

<img width="1030" alt="Captura de Tela 2024-04-06 às 10 18 13" src="https://github.com/sabrinabm94/javascript/assets/17547039/a120de44-4f35-4d98-9eaf-530ed818921a">

E ao captar o elemento do paragrafo (p), conseguimos acesso a algumas informações importantes dele, como `classList`, um array com todas suas classes, localização na página com as propriedades `clientHeight`, `clientLeft`, `clientTop` e `clientWidth`, o valor do seu `id`, `innerText` que é o conteúdo do seu texto desta tag html, entre outros: 

<img width="350" alt="Captura de Tela 2024-04-07 às 09 19 58" src="https://github.com/sabrinabm94/javascript/assets/17547039/14cbcbf5-18a1-4382-a24d-0d3cd13f5e79">

Com essas informações do elemento, podemos alterar o seu conteúdo de texto ou até mesmo, criar novos elementos filhos para esse elemento html, como também, modificar as informações deste elemento, deletar ou deletar até mesmo esse elemento. 
Vou mostrar mais sobre isso ao decorrer desse capítulo.

```javascript
// Selecionar elementos por tag
let headings = document.getElementsByTagName("h1");
console.log(headings);
```

```javascript
// Selecionar elementos usando seletores HTML - primeiro elemento
let firstParagraph = document.querySelector("p");
console.log(firstParagraph);
```

```javascript
// Selecionar elementos usando seletores HTML - lista de todos os elementos
let allParagraphs = document.querySelectorAll("p");
console.log(allParagraphs);
```

## 11.4. Manipulação de elementos

Podemos adicionar, remover e modificar elementos no DOM usando JavaScript.

```javascript
// Criar um novo elemento
let newParagraph = document.createElement("p");
newParagraph.textContent = "Novo parágrafo";

// Adicionar o novo elemento ao DOM
container.appendChild(newParagraph);

// Remover um elemento existente
container.removeChild(newParagraph);

// Modificar o conteúdo de um elemento existente
firstParagraph.textContent = "Parágrafo modificado";
```

## 11.5. Eventos

Os eventos permitem que você crie interatividade em suas páginas web, respondendo a ações do usuário, como cliques, mouseovers e teclas pressionadas.

```javascript
// Adicionar um evento de clique a um botão
button.addEventListener("click", function() {
    console.log("Botão clicado!");
});

// Adicionar um evento de mouseover a uma imagem
image.addEventListener("mouseover", function() {
    console.log("Mouse sobre a imagem!");
});
```

## 11.6. Estilos CSS

Podemos alterar os estilos CSS dos elementos do DOM usando JavaScript para criar efeitos visuais dinâmicos em nossas páginas web.

```javascript
// Alterar a cor de fundo de um elemento
container.style.backgroundColor = "lightblue";

// Alterar a largura de um elemento
newParagraph.style.width = "200px";

// Ocultar um elemento
firstParagraph.style.display = "none";
```

Vamos criar um exemplo prático de manipulação do DOM para adicionar um novo item a uma lista quando um botão for clicado.

```html
<!DOCTYPE html>
<html>
<head>
    <title>Manipulação do DOM</title>
</head>
<body>
    <ul id="lista">
        <li>Item 1</li>
        <li>Item 2</li>
    </ul>
    <button id="botao">Adicionar Item</button>

    <script>
        let button = document.getElementById("botao");
        let list = document.getElementById("lista");

        button.addEventListener("click", function() {
            let newItem = document.createElement("li");
            newItem.textContent = "Novo item";
            list.appendChild(newItem);
        });
    </script>
</body>
</html>
```

O DOM é uma parte fundamental do desenvolvimento web com JavaScript, e dominá-lo permitirá que você crie páginas web dinâmicas e interativas. Continuar explorando e praticando os conceitos apresentados neste capítulo será fundamental para o seu crescimento como desenvolvedor web. No próximo capítulo, exploraremos um conceito fundamental no desenvolvimento web: a diferença entre operações assíncronas e síncronas em JavaScript. Vamos entender como lidar com tarefas que podem ocorrer simultaneamente ou que precisam ser executadas em sequência, o que é essencial para criar aplicativos web performáticas e eficientes.