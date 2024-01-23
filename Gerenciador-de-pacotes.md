<html>
<body>
<!--StartFragment--><h2>NPM x YARN</h2>
<p>São gerenciamento de pacotes e dependências do javascript que automatiza a instalação, remoção e atualização das dependências de desenvolvimentos de projetos de front.</p>
<p>Seu arquivo de configurações bases é o <strong>package.json,</strong> utilizado para indicar as dependências do projeto e suas versões, usando para instalar as dependências quando o projeto é inicializado em um ambiente, inicializado com o comando <code>npm install</code> no diretório aonde estão estes arquivos.</p>
<h2>NPM</h2>
<p>é o gerenciador de pacotes padrão do node js, sendo instalado junto com ele e sendo o mais usado, entanto como começou a apresentar problemas de demora de instalação, atualizações, versões e segurança, abrindo campo para o seu competidor surgir o Yarn.</p>
<p>A instalação das dependências ocorre de forma não determinísticas, ou seja, muda de acordo com a ordem das dependências instaladas, gerando diferenciação entre os projetos.</p>
<p>Arquivos: <strong>package.json</strong></p>
<p>Diretório de instalação das dependências: <strong>node_modules/</strong></p>
<h2>Yarn</h2>
<p>Criado pelo Facebook, surgiu na promessa de ser mais rápido e seguro que o NPM.</p>
<p>Entanto o tanto o npm quando o yarn são compatíveis, podendo alternar entre eles num mesmo projeto. Também realiza a paralização de atividades e se tornando mais eficiente.</p>
<p>A instalação das dependências ocorre de forma determinística, baseada no arquivo <strong>yarn.lock</strong> definindo versões específicas de cada dependência e garantindo a mesma estrutura de arquivos em todos os ambientes do projeto, gerando assim ambientes similares e mais confiáveis.</p>
<p>Arquivos: <strong>package.json</strong> e <strong>yarn.lock</strong></p>
<p>Diretório de instalação das dependências: <strong>node_modules/</strong></p>
<h2>Principais comandos</h2>

NPM | YARN | Utilização
-- | -- | --
npm init | yarn init | inicializar o gerenciador
npm install -pacote- | yarn add -pacote- | instalar um pacote no projeto
npm update -pacote- | yarn upgrade -pacote- | atualizar um pacote do projeto
npm remove -pacote- | yarn remove -pacote- | remover um pacote do projeto


<h2>Referencias</h2>
<p><a href="https://www.alura.com.br/artigos/npm-vs-yarn">NPM vs Yarn: Quais as diferenças e qual é o melhor? | Alura</a></p>
<p><a href="https://pt.stackoverflow.com/questions/238580/quais-as-diferen%c3%a7as-entre-o-npm-e-o-yarn">Quais as diferenças entre o npm e o Yarn? - Stack Overflow em Português</a></p>
<!-- notionvc: 0e68b666-d13d-464d-8f44-9d733deed84b --><!--EndFragment-->
</body>
</html>## NPM x YARN

São gerenciamento de pacotes e dependências do javascript que automatiza a instalação, remoção e atualização das dependências de desenvolvimentos de projetos de front.

Seu arquivo de configurações bases é o **package.json,** utilizado para indicar as dependências do projeto e suas versões, usando para instalar as dependências quando o projeto é inicializado em um ambiente, inicializado com o comando `npm install` no diretório aonde estão estes arquivos.

## NPM

é o gerenciador de pacotes padrão do node js, sendo instalado junto com ele e sendo o mais usado, entanto como começou a apresentar problemas de demora de instalação, atualizações, versões e segurança, abrindo campo para o seu competidor surgir o Yarn.

A instalação das dependências ocorre de forma não determinísticas, ou seja, muda de acordo com a ordem das dependências instaladas, gerando diferenciação entre os projetos.

Arquivos: **package.json**

Diretório de instalação das dependências: **node_modules/**

## Yarn

Criado pelo Facebook, surgiu na promessa de ser mais rápido e seguro que o NPM.

Entanto o tanto o npm quando o yarn são compatíveis, podendo alternar entre eles num mesmo projeto. Também realiza a paralização de atividades e se tornando mais eficiente.

A instalação das dependências ocorre de forma determinística, baseada no arquivo **yarn.lock** definindo versões específicas de cada dependência e garantindo a mesma estrutura de arquivos em todos os ambientes do projeto, gerando assim ambientes similares e mais confiáveis.

Arquivos: **package.json** e **yarn.lock**

Diretório de instalação das dependências: **node_modules/**

## Principais comandos

| NPM | YARN | Utilização |
| --- | --- | --- |
| npm init | yarn init | inicializar o gerenciador |
| npm install -pacote- | yarn add -pacote- | instalar um pacote no projeto |
| npm update -pacote- | yarn upgrade -pacote- | atualizar um pacote do projeto |
| npm remove -pacote- | yarn remove -pacote- | remover um pacote do projeto |

## Complementos

[NPM vs Yarn: Quais as diferenças e qual é o melhor? | Alura](https://www.alura.com.br/artigos/npm-vs-yarn)

[Quais as diferenças entre o npm e o Yarn? - Stack Overflow em Português](https://pt.stackoverflow.com/questions/238580/quais-as-diferen%c3%a7as-entre-o-npm-e-o-yarn)