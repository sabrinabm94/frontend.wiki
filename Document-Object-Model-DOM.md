# DOM
É cópia de um arquivo html o apresentando em árvore. O arquivo html é tratado como se fosse uma árvore de nódulos onde cada nódulo representa objetos do documento. E nesse processo geral uma interface de programação para o html.
Por meio do DOM, temos métodos para acessar a árvore de elementos de um arquivo html onde se pode usar eventos javascript para manipular o html.

![0_JpMrrdwOA-dfbB76](https://github.com/sabrinabm94/javascript/assets/17547039/ea0a0bc7-df18-42ea-8970-acb995047b4b)

## Manipulação
Podemos remover, adicionar e alterar elementos no html manipulando o DOM.
No exemplo abaixo, vamos adicionar uma lista de frutas a uma tela html.

```js
let fruits = ['redberry', 'blueberry', 'blackberry', 'raspberry'];

let htmlList = document.createElement('ul');
htmlList.classList.add('fruits-list');
let htmlBody = document.getElementsByTagName('body');
htmlBody[0].appendChild(htmlList);

let htmlListInBody = document.getElementsByClassName('fruits-list');
console.log(htmlListInBody[0]);

for(let i = 0; i < fruits.length; i++) {
let htmlListItem = document.createElement('li');
let htmlListItemText = document.creatTextNode(fruits[i]);
htmlListItem.appendChild(htmlListItemText);
htmlListInBody[0].appendChild(htmlListItem);
}

```

# Atualização 
Cada vez que tem uma alteração no html o seu DOM será atualizado pois a estrutura de nódulos correspondente aquele html deverá ser atualizado.