# HTML

O HTML, abreviação de **HyperText Markup Language**, é uma linguagem de marcação fundamental para a criação de páginas web. Ele descreve a estrutura básica de uma página, definindo elementos como cabeçalhos, parágrafos, links, imagens e outros componentes.

No HTML, diversas tags são essenciais para estruturar e formatar conteúdo em uma página web. Entre as mais utilizadas, destacam-se a `<div>`, que é uma divisão genérica usada para agrupar elementos e aplicar estilos; a `<p>`, que define um parágrafo de texto; a `<a>`, que cria um link para outras páginas ou recursos; a `<img>`, responsável por exibir imagens na página; e a `<ul>` e `<ol>`, que criam listas não ordenadas e ordenadas, respectivamente. Por exemplo:

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Exemplo de arquivo HTML</title>
</head>
<body>
<div id="content">
    <h1>Título da Página</h1>
    <p>Este é um parágrafo de exemplo.</p>
    <a href="https://exemplo.com" target="_self" aria-label="Link para exemplo">Link para Exemplo</a>
    <img src="imagem.jpg" alt="Imagem de Exemplo">
    <ul>
        <li>Item 1</li>
        <li>Item 2</li>
        <li>Item 3</li>
    </ul>
    <ol>
        <li>Item A</li>
        <li>Item B</li>
        <li>Item C</li>
    </ol>
</div>
</body>
</html>
```

Essas são apenas algumas das tags mais utilizadas no HTML, e cada uma desempenha um papel importante na estruturação e formatação do conteúdo das páginas web. 

Para facilitar o entendimento da interação do HTML com o JavaScript, apresentarei um exemplo simplificado com um título:

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Exemplo de arquivo HTML</title>
</head>
<body>
    <h1 style="color:red;">Título de exemplo em arquivo HTML</h1>
</body>
</html>
```

Este exemplo mostra um título `<h1>` com o texto "Título de exemplo em arquivo HTML" e adiciona um estilo para tornar o título vermelho, e na imagem abaixo podemos ver o resultado da leitura desse arquivo HTML pelo navegador.

![Exemplo de arquivo HTML com título vermelho](https://github.com/sabrinabm94/javascript/assets/17547039/2ba626a2-5f39-458c-89f6-467bee631f57)

Ao explorar a aba `Elements` das **ferramentas de desenvolvedor** do navegador, é possível visualizar a estrutura do HTML que criamos no arquivo, além da versão apresentada pelo navegador.

## Por que o HTML é importante para aprender sobre JavaScript?

O HTML desempenha um papel fundamental no contexto do JavaScript, pois oferece a estrutura necessária para a incorporação e execução de scripts JavaScript nos navegadores da web. Ao utilizar o HTML como base, é possível integrar scripts JavaScript em uma página web e interagir de forma dinâmica com o conteúdo. Isso possibilita a modificação do conteúdo, resposta a eventos do usuário e atualização em tempo real, proporcionando uma experiência dinâmica e fluida.

Essa interação entre HTML, JavaScript e o navegador é crucial para criar experiências interativas e dinâmicas na web, permitindo aos desenvolvedores criar aplicativos web sofisticados e envolventes para os usuários. Mais sobre o HTML será abordado nos próximos capítulos.