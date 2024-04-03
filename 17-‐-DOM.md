# DOM (Document Object Model)
O DOM (Document Object Model) é uma representação em árvore de um arquivo HTML, onde cada nó da árvore representa um objeto do documento. Ele fornece uma interface de programação para o HTML, permitindo manipular dinamicamente os elementos da página.

Por meio do DOM, temos métodos para acessar e manipular a estrutura de elementos de um arquivo HTML, bem como para associar eventos JavaScript a esses elementos para interação do usuário.

![DOM](https://github.com/sabrinabm94/javascript/assets/17547039/ea0a0bc7-df18-42ea-8970-acb995047b4b)

## Acesso aos Elementos
Antes de manipular os elementos, é necessário obtê-los através do DOM. As formas mais comuns de fazer isso são por tag, id e classe.

```javascript
// Busca por tag
let title = document.getElementsByTagName('h1')[0]; // Retorna o primeiro elemento h1 encontrado

// Busca por id
let list = document.getElementById('list'); // Retorna o elemento com o id especificado

// Busca por classe
let listItems = document.getElementsByClassName('list-item'); // Retorna uma lista de elementos com a classe especificada

// Forma mais recomendada de selecionar elementos
document.querySelectorAll(".list-item"); // Retorna uma lista de elementos com a classe especificada
document.querySelector("#list"); // Retorna o elemento com o id especificado
```

## Manipulação dos Elementos

É possível adicionar, remover e alterar elementos HTML por meio da manipulação do DOM.

No exemplo a seguir, vamos adicionar uma lista de frutas a uma página HTML:

```javascript
let fruits = ['redberry', 'blueberry', 'blackberry', 'raspberry'];

// Criando a lista ul
let htmlList = document.createElement('ul');
htmlList.classList.add('fruits-list');
let htmlBody = document.getElementsByTagName('body')[0];
htmlBody.appendChild(htmlList);

// Selecionando a lista ul recém-criada
let htmlListInBody = document.getElementsByClassName('fruits-list')[0];

// Adicionando os itens da lista de frutas
for(let i = 0; i < fruits.length; i++) {
    let htmlListItem = document.createElement('li');
    let htmlListItemText = document.createTextNode(fruits[i]);
    htmlListItem.appendChild(htmlListItemText);
    htmlListInBody.appendChild(htmlListItem);
}
```

## Atualização Automática do DOM

Qualquer alteração feita no HTML refletirá automaticamente no DOM, pois a estrutura de nós correspondente ao HTML será atualizada dinamicamente. Isso garante que a página permaneça sincronizada com as mudanças no conteúdo ou na estrutura do documento HTML.