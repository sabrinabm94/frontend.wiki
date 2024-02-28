# Eventos
São formas de mapear as ações do usuário na página e com eles podemos criar comportamentos novos em resposta como animações, abertura/fechamento de menus, troca de imagens... 
Os principais eventos mapeados são movimento e clique do mouse, carregamento de página, rolagem e etc.

## Onload
É ativado ao carregar a página do navegador, podendo rastrear quando isso acontece e tomar ações perante.

```js
window.onload = function() {
console.log("Após carregar o DOM");
}

console.log("Carregou o arquivo js");
```


