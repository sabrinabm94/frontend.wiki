# HTML

O HTML, abreviação de HyperText Markup Language, é uma linguagem de marcação fundamental para a criação de páginas web. Ele descreve a estrutura básica de uma página, definindo elementos como cabeçalhos, parágrafos, links, imagens e outros componentes.

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Exemplo de arquivo HTML</title>
</head>
<body>
    <h1>Título de exemplo em arquivo HTML</h1>
</body>
</html>
```

A função do arquivo HTML acima é mostrar um título `<h1>` com o texto "Título de exemplo em arquivo HTML".

![Exemplo de arquivo HTML com título](https://github.com/sabrinabm94/javascript/assets/17547039/e879cd89-6e71-4c08-9226-9e7246469b85)

Na imagem, podemos ver tanto o navegador interpretando o arquivo HTML quanto a sua estrutura exposta na aba `Elementos` das **ferramentas de desenvolvedor** do navegador.


### Por que o HTML é importante para aprender sobre Javascript?

O HTML desempenha um papel fundamental no contexto do JavaScript, pois oferece a estrutura necessária para a incorporação e execução de scripts JavaScript nos navegadores da web. Ao utilizar o HTML como base, é possível integrar scripts JavaScript em uma página web e interagir de forma dinâmica com o conteúdo. Isso possibilita a modificação do conteúdo, resposta a eventos do usuário e atualização em tempo real, proporcionando uma experiência dinâmica e fluida.

Essa interação entre HTML, JavaScript e o navegador é crucial para criar experiências interativas e dinâmicas na web, permitindo aos desenvolvedores criar aplicativos web sofisticados e envolventes para os usuários.


## Como Rodar um Script de JavaScript?

Para rodar um script JavaScript, primeiro, você precisa criar um arquivo contendo o código JavaScript desejado. Em seguida, é necessário ter um arquivo HTML para incluir o script JavaScript e visualizar o resultado no navegador. Depois de criar esses arquivos, você pode abrir o arquivo HTML em seu navegador favorito para executar o script JavaScript e interagir com ele.

### Criando um arquivo JavaScript:

Primeiro, você precisa ter um arquivo contendo o código JavaScript que deseja executar. Você pode criar um novo arquivo de texto simples usando o Bloco de Notas ou qualquer editor de texto que preferir. 

Nesse arquivo, você escreverá seu código JavaScript. Por exemplo, você pode criar um arquivo chamado `meuScript.js` e escrever algumas instruções simples, como:

```javascript
alert("Olá, mundo!");
```

![Conteúdo do arquivo meuScript.js](https://github.com/sabrinabm94/javascript/assets/17547039/ef2c95fe-978b-4114-8132-df0560fcea63)


### Criando um arquivo HTML:

Em seguida, você precisa criar um arquivo HTML para incluir o seu script JavaScript e visualizar o resultado no navegador. Você também pode fazer isso usando um editor de texto simples. Crie um novo arquivo chamado `index.html` e adicione o seguinte código:

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Meu Script JavaScript</title>
</head>
<body>
    <h1>Executando JavaScript no Navegador</h1>
    <script src="meuScript.js"></script>
</body>
</html>
```

No campo `src` da tag `<script>`, adicionamos o caminho aonde está localizado o script de js criado em sua máquina. 
Como tanto o arquivo index.html quanto o meuScript.js estão localizados no mesmo diretório, somente é necessário indicar o nome do arquivo javascript no `src`, juntamente com sua extensão `.js`.

### Abrindo o arquivo HTML no navegador:

Agora, basta abrir o arquivo `index.html` que você acabou de criar em seu navegador favorito. Para isso, vá até a pasta onde você salvou o arquivo, clique com o botão direito no arquivo `index.html` e selecione a opção "Abrir com" e, em seguida, escolha o navegador que deseja usar. 

<img width="761" alt="Abrindo arquivo index.html no navegador" src="https://github.com/sabrinabm94/javascript/assets/17547039/30757a8d-6df8-49e1-a96a-462c05795fca">


O navegador abrirá o arquivo HTML e executará o script JavaScript contido nele.

![Resultado do index.html no navegador](https://github.com/sabrinabm94/javascript/assets/17547039/e8a165b6-83e7-415f-8ad1-9caea8990e59)


### Interagindo com o JavaScript no navegador:

Uma vez que o navegador executa o script JavaScript, você verá o resultado da execução. No nosso exemplo simples, você verá uma caixa de diálogo com a mensagem "Olá, mundo!". Isso acontece porque o código JavaScript instrui o navegador a exibir essa mensagem usando o comando `alert()`. Essa é apenas uma das muitas maneiras pelas quais o JavaScript pode interagir com o navegador. Ele pode ser usado para manipular elementos HTML, responder a eventos do usuário, fazer requisições para servidores web, entre outras coisas.

Experimente criar seus próprios scripts e entender um pouco mais da interação do JavaScript com o navegador!

**Dica**

Utilize o editor de código **Visual Studio Code** para facilitar a escrita dos seus arquivos JavaScript. 

O **VS Code** é um editor de código-fonte desenvolvido pela Microsoft, amplamente utilizado pela sua simplicidade, eficiência e vasta gama de extensões. Ele oferece recursos poderosos, como realce de sintaxe, autocompletar, depuração integrada e controle de versão, que tornam a programação mais produtiva e agradável. 

Ao longo deste livro, exploraremos mais sobre o VS Code e como aproveitar ao máximo suas funcionalidades para desenvolver aplicativos JavaScript de forma eficiente.