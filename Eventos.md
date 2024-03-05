# Eventos
São formas de mapear as ações do usuário na página e com eles podemos criar comportamentos novos em resposta como animações, abertura/fechamento de menus, troca de imagens... 
Os principais eventos mapeados são movimento e clique do mouse, carregamento de página, rolagem e etc.

## Load
É ativado ao carregar a página do navegador, podendo rastrear quando isso acontece e tomar ações perante.

```js
window.onload = function() {
console.log("Terminou de carregar o DOM");
}

console.log("Carregou o arquivo js");
```

## Click
É acionado quando um elemento com esse evento mapeado é clicado.

```js
let button = document.querySelector(".btn");
console.log(button);

button.addEventListener("click", function() {
console.log("clicou");
this.style.color = "red"; //o elemento clicado terá texto vermelho
});
```

### Double click
É acionado quando um elemento com esse evento mapeado é clicado duas vezes seguidamente.

```js
button.addEventListener("dbclick", function() {
console.log("clicou duplamente");
});

