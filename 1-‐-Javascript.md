# JavaScript: A Linguagem da Web Moderna

JavaScript, originalmente denominado EcmaScript, é uma linguagem de programação de alto nível que desempenha um papel fundamental na criação de páginas web, juntamente com HTML e CSS. Seu nome correto é EcmaScript, derivado do nome da organização internacional Ecma International, que define os padrões para a linguagem.

## Por que JavaScript é tão popular?

Uma das principais razões para a popularidade do JavaScript é sua capacidade de tornar as páginas da web interativas e dinâmicas. Ele permite que os desenvolvedores adicionem funcionalidades como animações, validações de formulários, janelas modais, entre outras, tornando a experiência do usuário mais rica e envolvente.

No desenvolvimento front-end, o JavaScript é essencial. Ele é usado para manipular o conteúdo HTML e estilizar as páginas com CSS. Por meio do JavaScript, é possível alterar dinamicamente o conteúdo e o estilo das páginas, responder a eventos do usuário e criar interfaces de usuário interativas.

Além de ser amplamente utilizado no front-end, o JavaScript também é uma opção popular para o desenvolvimento back-end, graças ao Node.js. Com o Node.js, os desenvolvedores podem criar aplicativos de servidor altamente escaláveis e eficientes usando JavaScript, tanto no lado do cliente quanto no servidor.

O JavaScript possui um ecossistema extremamente rico, com uma grande variedade de bibliotecas e frameworks que simplificam o desenvolvimento de aplicativos web. Frameworks como React, Angular e Vue.js são amplamente utilizados para criar interfaces de usuário sofisticadas e reativas, enquanto bibliotecas como jQuery simplificam a manipulação do DOM e as requisições AJAX.

Uma grande vantagem do JavaScript é que ele é suportado por todos os principais navegadores da web, como Chrome, Firefox, Safari e Edge. Isso significa que os aplicativos desenvolvidos em JavaScript podem ser executados em uma ampla variedade de dispositivos e sistemas operacionais, desde desktops até dispositivos móveis.

O JavaScript possui uma comunidade extremamente ativa de desenvolvedores, que contribuem com tutoriais, bibliotecas de código aberto, fóruns de discussão e muito mais. Essa comunidade vibrante ajuda a impulsionar a inovação e o avanço da linguagem, mantendo-a relevante e atualizada.

JavaScript é uma linguagem versátil e flexível, permitindo o desenvolvimento de uma ampla variedade de aplicativos, desde simples scripts até aplicativos de grande escala. Sua sintaxe é fácil de aprender para iniciantes, mas também oferece recursos avançados para desenvolvedores experientes.

## Características da Linguagem

JavaScript possui tipagem dinâmica e fraca, o que significa que as variáveis podem mudar de tipo durante a execução do programa e não requerem uma tipagem estrita. Além disso, é sensível a maiúsculas e minúsculas, e o uso de ponto e vírgula no final das linhas é opcional.

```javascript
// Exemplo da característica de tipagem fraca e dinâmica do JavaScript
let variable = 10; // Inicialmente, 'variable' é o número inteiro 10
console.log(variable); // Saída: 10

variable = "texto"; // Agora, 'variable' se tornou uma string
console.log(variable); // Saída: texto

// Exemplo de case sensitive
let texto = "Olá mundo!";
console.log(texto); // Saída: Olá mundo!

// Variáveis são sensíveis a maiúsculas e minúsculas
console.log(Texto); // Erro: Uncaught ReferenceError: Texto is not defined
// Correção: Use o mesmo nome de variável definido anteriormente, neste caso, 'texto' e não 'Texto'

// Exemplo de erro de case sensitive
let numero = 42;
console.log(Numero); // Erro: Uncaught ReferenceError: Numero is not defined
// Correção: Use o mesmo nome de variável definido anteriormente, neste caso, 'numero' e não 'Numero'
```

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

### Ferramentas de desenvolvedor dos navegadores

As ferramentas de desenvolvedor são essenciais para os desenvolvedores, pois oferecem uma maneira conveniente de inspecionar, depurar e otimizar o código HTML, CSS e JavaScript de uma página web. Com essas ferramentas, os desenvolvedores podem visualizar a estrutura da página, identificar e corrigir erros de código, testar o desempenho da página, analisar solicitações de rede e muito mais.

Além disso, as ferramentas de desenvolvedor permitem que os desenvolvedores simulem diferentes dispositivos e ambientes de usuário, garantindo que suas aplicações sejam compatíveis e ofereçam uma experiência consistente em uma variedade de plataformas e dispositivos.

Para abrir as ferramentas de desenvolvedor do navegador e inspecionar elementos HTML, é necessário seguir alguns passos, podendo variar de navegador para navegador. No Google Chrome, por exemplo, você pode utilizar as ferramentas de desenvolvedor seguindo os passos abaixo:

- **Acessando as ferramentas de desenvolvedor com o botão direito do mouse**:
  Clique com o botão direito do mouse na página web e selecione a opção "Inspecionar" no menu suspenso. Ou pressione `Ctrl + Shift + I` (Windows/Linux) ou `Cmd + Option + I` (Mac) para abrir as ferramentas de desenvolvedor.

![Abrindo ferramentas de desenvolvedor do navegador pelo mouse](https://github.com/sabrinabm94/javascript/assets/17547039/331853e9-c77e-4579-a30c-94c18593799c)

- **Acessando as ferramentas de desenvolvedor pelo menu**:
  Você também pode acessar as ferramentas de desenvolvedor indo para o menu do Chrome (três pontos verticais no canto superior direito) -> "Mais ferramentas" -> "Ferramentas do desenvolvedor".

![Abrindo ferramentas de desenvolvedor do navegador pelo menu](https://github.com/sabrinabm94/javascript/assets/17547039/9cbd54ea-0e24-4a13-8ffe-15885eec8956)

Depois de abrir as ferramentas de desenvolvedor, você verá uma janela dividida em várias seções. Clique na guia "Elementos" para visualizar a estrutura HTML da página. Você pode navegar pelo código HTML, selecionar elementos específicos na página e visualizar e modificar seus estilos e atributos. Isso é útil para entender como a página está estruturada e como os elementos estão estilizados.

### Importância das Ferramentas de Desenvolvedor

As ferramentas de desenvolvedor são essenciais para os desenvolvedores, pois oferecem uma maneira eficiente de inspecionar, depurar e otimizar o código de uma página web. Permitindo uma visão detalhada e interativa do código HTML, CSS e JavaScript, essas ferramentas ajudam os desenvolvedores a entenderem melhor como suas páginas são construídas e a solucionarem problemas rapidamente.

Ao inspecionar elementos HTML, os desenvolvedores podem identificar facilmente erros no código, entender a estrutura da página e ajustar o layout conforme necessário. Isso facilita o desenvolvimento de páginas web responsivas e compatíveis com uma variedade de dispositivos e navegadores.

Por meio das ferramentas de desenvolvedor, os desenvolvedores podem também otimizar o desempenho da página, identificando áreas que podem ser melhoradas em termos de velocidade de carregamento e uso de recursos. Isso contribui para uma experiência de usuário mais rápida e fluida, melhorando a satisfação do usuário e a eficácia da página, entanto, esses recursos mais avançados trarei em um próximo livro.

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

## Importância do JavaScript para a Web

Desde sua criação por Brendan Eich em 1995, o JavaScript evoluiu significativamente, tornando-se a linguagem de programação mais popular do mundo, especialmente devido à sua execução nos navegadores da web sem a necessidade de um setup adicional.

A importância do JavaScript na web moderna é inegável. Amplamente utilizado, ele desempenha um papel fundamental ao manipular o HTML, alterar estilos, modificar a estrutura do documento e criar ou manipular eventos.

Além disso, com o surgimento do Node.js, o JavaScript expandiu suas fronteiras, sendo empregado também no desenvolvimento de aplicações no lado do servidor, o que amplia sua aplicabilidade para o desenvolvimento full-stack.

JavaScript possibilita tornar as páginas da web mais dinâmicas e interativas, permitindo aos desenvolvedores criar experiências envolventes para os usuários. Desde a validação de formulários até a atualização de conteúdo em tempo real, o JavaScript oferece uma gama versátil de funcionalidades que contribuem significativamente para a experiência do usuário na web.

Hoje, o JavaScript é conhecido como a "linguagem da internet", devido à sua abrangência na web atualmente. É a linguagem essencial para interatividade em páginas web, permitindo a criação de experiências dinâmicas e responsivas para os usuários. Seu amplo suporte em diferentes navegadores e plataformas faz dela uma escolha preferida para desenvolvimento web.

Embora bibliotecas e frameworks JavaScript, como React, Angular e Vue.js, simplifiquem o desenvolvimento web, é crucial entender os fundamentos da linguagem antes de utilizá-las. Compreender os conceitos básicos, como variáveis, loops, funções e manipulação de eventos, permite aos desenvolvedores criar código mais eficiente, manutenível e escalável. Portanto, aprender JavaScript antes de se aprofundar em bibliotecas e frameworks é fundamental para construir uma base sólida e compreender plenamente o ecossistema JavaScript.