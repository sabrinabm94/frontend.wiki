## Síncrono - sync

O termo "síncrono" refere-se a uma função que pausa a execução para realizar uma tarefa, continuando apenas após a conclusão dessa tarefa. Por exemplo:

```js
function syncFunction(string) {
  return string;
}

const result = syncFunction('Hello world!');
console.log(result); // Retorna: Hello world!
```

Neste exemplo simples, a função `syncFunction` é síncrona, o que significa que ela executa imediatamente e retorna o texto passado como argumento. Aqui, o texto 'Olá mundo!' é passado como argumento, e o resultado é impresso no console.

## Funções assíncronas - async functions

As funções assíncronas são aquelas que não bloqueiam a execução do código enquanto esperam por uma tarefa ser concluída. Em vez disso, elas continuam a executar outras operações enquanto aguardam o resultado da tarefa assíncrona. Veja um exemplo:

```js
async function asyncFunction(string) {
  // Simulando um tempo de espera de 1 segundo
  await new Promise(resolve => setTimeout(resolve, 1000));
  return string;
}

// Chamada da função assíncrona
asyncFunction('Hello world!').then(result => {
  console.log(result); // Saída após aproximadamente 1 segundo: Hello world!
});
```

Neste exemplo, a função `asyncFunction` é assíncrona. Ela aguarda um segundo (simulado com `setTimeout`) antes de retornar o texto 'Olá mundo!'. A palavra-chave `async` antes da definição da função indica que ela é assíncrona. A chamada da função é feita usando `.then()` para lidar com o resultado após a espera.

### Callbacks

Callbacks são funções que são passadas como argumentos para outras funções e executadas após a conclusão de uma determinada operação. Elas são comumente usadas em JavaScript para lidar com operações assíncronas. Aqui está um exemplo:

```js
// Função assíncrona que retorna um texto após um certo tempo
function asyncFunctionHell(callback) {
  // Simulando um tempo de espera de 1 segundo
  setTimeout(() => {
    callback('Hello');
    setTimeout(() => {
      callback('world');
      setTimeout(() => {
        callback('!');
      }, 1000);
    }, 1000);
  }, 1000);
}

// Chamada da função com callback hell
asyncFunctionHell(firstText => {
  console.log(firstText); // Saída após aproximadamente 1 segundo: Hello
  asyncFunctionHell(secondText => {
    console.log(secondText); // Saída após aproximadamente 2 segundos: world
  });
asyncFunctionHell(thirdText => {
    console.log(thirdText); // Saída após aproximadamente 3 segundos: !
  });
});
```

Neste exemplo, a função `asyncFunctionHell` utiliza tres callbacks aninhados para lidar com a execução assíncrona. Quando a primeira parte do texto é retornada após 1 segundo, a segunda parte é retornada após mais 1 segundo e a terceira em mais um segundo, totalizando 3 seguros de execução do encadeamento, criando uma estrutura de callback hell. 
Isso torna o código mais difícil de ler e manter à medida que mais operações assíncronas são adicionadas e para evitar essas situações usamos as promises.

## Promises

Promises são objetos que representam o resultado de uma operação assíncrona. Elas podem estar em um dos três estados: pendente, realizada (resolved) ou rejeitada (rejected). As Promises são úteis para lidar com código assíncrono de forma mais organizada. Veja um exemplo:

```js
// Função assíncrona que retorna um texto
function asyncFunctionNew(text) {
  return new Promise((resolve, reject) => {
    resolve(text);
  });
}

// Chamada da função com Promise
asyncFunctionNew('Hello')
  .then(firstText => {
    console.log(firstText); // Saída: Hello
    // Retorna a segunda parte
    return asyncFunctionNew('world!');
  })
  .then(secondText => {
    console.log(secondText); // Saída: world!
  });
```

Neste exemplo, `asyncFunctionNew` retorna uma Promise que é resolvida com o texto 'Hello'. Usamos `.then()` para lidar com o resultado da Promise e encadear operações assíncronas de forma clara e concisa. Isso evita o "callback hell" e torna o código mais legível.

### Await

O `await` é uma palavra-chave usada dentro de funções `async` em JavaScript para aguardar a conclusão de uma operação assíncrona. Quando utilizada com uma Promise, ela pausa a execução do código até que a Promise seja resolvida, permitindo que você trabalhe com o resultado como se fosse síncrono. Aqui está um exemplo:

```jsx
const jolteon = await fetch('https://pokeapi.co/api/v2/pokemon/135')
  .then(response => response.json());

console.log(jolteon.name);
```

O `await` é útil para garantir que certas operações sejam executadas de forma sequencial, evitando o paralelismo e tornando o código mais fácil de entender.

### Fetch

O `fetch` é uma função incorporada do JavaScript usada para fazer requisições HTTP para servidores web. Ela retorna uma Promise que resolve a resposta da requisição HTTP. Aqui está um exemplo de como usá-lo:

```jsx
try {
  const firstPokemon = fetch('https://pokeapi.co/api/v2/pokemon/1/');

  firstPokemon
    .then(response => {
      // Verifica se a resposta não é bem-sucedida
      if (!response.ok) {
        throw new Error('Erro ao carregar os dados do Pokémon');
      }
      return response.json();
    })
    .then(response => {
      console.log(response);
    })
    .catch(error => {
      console.error('Ocorreu um erro:', error);
    });
} catch (error) {
  console.error('Ocorreu um erro ao executar a requisição:', error);
}
```

Neste código:

- O bloco `try` envolve todo o código que faz a requisição usando o `fetch`.
- Dentro do primeiro `.then()`, verificamos se a resposta não é bem-sucedida usando `response.ok`. Se não for, lançamos um erro com `throw new Error('Mensagem de erro')`.
- O `.catch()` no final captura qualquer erro que ocorra durante o processo de requisição ou manipulação dos dados.

Este código garante que quaisquer erros durante a requisição ou manipulação dos dados serão capturados e tratados adequadamente, tornando a aplicação mais robusta e resistente a falhas.

### Promise.all

`Promise.all` é um método usado para executar várias Promises em paralelo e aguardar que todas elas sejam resolvidas. Ele recebe um array de Promises como argumento e retorna uma nova Promise que é resolvida quando todas as Promises do array forem resolvidas, ou rejeitada se uma das Promises for rejeitada. Aqui está um exemplo:

```jsx
Promise.all([
  new Promise(resolve => setTimeout(resolve, 1500)),
  new Promise(resolve => setTimeout(resolve, 900)),
  new Promise(resolve => setTimeout(resolve, 2200))
])
.then(results => results.length.b.c)
.then(c => console.info(c))
.catch(err => console.error(err))
```

O `Promise.all` é útil quando você precisa executar várias operações assíncronas simultaneamente e só deseja continuar quando todas forem concluídas com sucesso.

### Promise.allSettled

`Promise.allSettled` é semelhante ao `Promise.all`, mas em vez de interromper se uma Promise for rejeitada, ele aguarda que todas as Promises sejam concluídas, independentemente de terem sido resolvidas ou rejeitadas. Aqui está um exemplo:

```jsx
const promises = [ fetch('index.html'), fetch('https://does-not-exist/') ];
const results = await Promise.allSettled(promises);
const successfulPromises = results.filter(p => p.status === 'fulfilled');

// retornando
[
  { status: 'resolved', value: 'valor da resolução' },
  { status: 'rejected', reason: 'mensagem de erro' }
]
```

`Promise.allSettled` é útil quando você precisa executar várias operações assíncronas e deseja lidar com o resultado de todas, independentemente de serem bem-sucedidas ou falharem.

### Promise.race

`Promise.race` é um método usado para executar várias Promises em paralelo e aguardar a primeira delas ser resolvida ou rejeitada. Ele recebe um array de Promises como argumento e retorna uma nova Promise que é resolvida ou rejeitada assim que uma das Promises do array for resolvida ou rejeitada. Aqui está um exemplo:

```jsx
const p1 = Promise.race([
  new Promise(resolve => setTimeout(resolve, 4000)),
  new Promise((resolve, reject) => setTimeout(reject, 8000))
])

const p2 = Promise.race([
  p1,
  new Promise(resolve => setTimeout(resolve, 6000)),
  new Promise(resolve => setTimeout(resolve, 10000)),
  new Promise((resolve, reject) => setTimeout(reject, 2000))
])

p2.then(result => console.log(result))
p2.catch(err => console.error(err))
```

`Promise.race` é útil quando você deseja lidar com a resposta da primeira operação assíncrona a ser concluída, seja ela um sucesso ou uma falha.

## Observable
Observable é uma técnica utilizada para compartilhar dados, podendo ser vista como uma evolução das promises. Para entender melhor essa evolução, vamos compará-las e destacar algumas vantagens dos observables sobre as promises:

| Observables | Promises |
| --- | --- |
| Emitem múltiplos valores ao longo do tempo. | Emitem apenas um valor por vez. |
| São preguiçosos: não são executados até nos inscrevermos neles usando o método `subscribe()`. | Não são preguiçosos: executam imediatamente após a criação. |
| Permitem assinaturas canceláveis usando o método `unsubscribe()`, que interrompe a recepção de novos valores pelo ouvinte. | Não são canceláveis. |
| Fornecem operações como map, forEach, filter, reduce, retry e retryWhen. | Não fornecem essas operações. |
| Enviam erros para os assinantes. | Empurram erros para as promises filhas. |

Os observables têm três callbacks principais: `complete`, `next` e `error`. Isso significa que podemos realizar ações quando o fluxo de dados é concluído, quando um novo valor é emitido ou quando ocorre um erro.

Aqui está um exemplo de como utilizar observables em JavaScript:

```jsx
oneFunction = new Observable((observer) => {
    observer.next('1');
    observer.next('2');
		observer.error('ERRO!');
  });

this.oneFunction.subscribe();
this.oneFunction.unsubscribe(); // Lembre-se sempre de cancelar a inscrição no observable após o uso, para evitar problemas de desempenho, por exemplo, ao destruir o componente ou serviço.
```

Neste exemplo, criamos um observable chamado `oneFunction`. Dentro dele, emitimos dois valores usando `observer.next('1')` e `observer.next('2')`. Em seguida, geramos um erro usando `observer.error('ERRO!')`. Depois, nos inscrevemos no observable usando `this.oneFunction.subscribe()`. Por fim, cancelamos a inscrição no observable usando `this.oneFunction.unsubscribe()`.

Os observables oferecem uma maneira poderosa de lidar com fluxos de dados em tempo real em aplicações web, proporcionando uma maior flexibilidade e controle sobre os dados que estamos manipulando.

## Então, qual é a melhor forma de lidar com funções assíncronas no javascript?
Ao escolher a melhor abordagem para lidar com funções assíncronas no JavaScript moderno, é preciso levar em consideração tanto a performance quanto os princípios de código claro (clear code) e boas práticas de desenvolvimento. 
Embora todas as opções apresentadas aqui tenham seu lugar e uso adequado, é importante destacar que as promises, especialmente em conjunto com o `await` e o `fetch`, tendem a ser a escolha mais eficiente e legível na maioria dos casos.

As promises oferecem um modelo mais organizado e flexível para lidar com operações assíncronas, permitindo encadear várias chamadas de forma clara e concisa. O `await` complementa as promises, tornando o código ainda mais legível ao aguardar a conclusão de uma operação assíncrona antes de prosseguir.

O `fetch`, por sua vez, é uma abordagem moderna e poderosa para fazer requisições HTTP em JavaScript, integrando-se perfeitamente com as promises e oferecendo uma maneira simples e intuitiva de interagir com APIs de servidores.

Quando se trata de executar várias operações assíncronas simultaneamente, o `Promise.all` é uma escolha eficiente, aguardando a conclusão de todas as promises antes de prosseguir. Se precisarmos lidar com o resultado de várias operações assíncronas, independentemente de serem bem-sucedidas ou falharem, o `Promise.allSettled` é a opção adequada.

Por fim, o `Observable`, embora ofereça recursos avançados para lidar com fluxos de dados em tempo real, pode ser uma escolha mais complexa e geralmente é reservado para casos específicos em que precisamos lidar com dados que mudam ao longo do tempo de forma contínua. 
Um exemplo de aplicação web que se beneficiaria mais do uso do `Observable` do que de uma `Promise` seria um aplicativo de monitoramento de sensores em tempo real, como um painel de controle para monitorar a temperatura em vários locais. Nesse caso, os dados dos sensores estão em constante fluxo e precisam ser atualizados em tempo real na interface do usuário. Utilizar `Observable` permitiria lidar de forma mais eficiente com esses fluxos contínuos de dados, garantindo uma experiência de usuário mais responsiva e em tempo real. 
Além disso, os `Observables` oferecem operadores poderosos, como `map`, `filter` e `reduce`, que podem ser úteis para transformar e manipular esses fluxos de dados dinâmicos de maneira concisa e eficiente.

Em resumo, ao escolher a melhor abordagem para funções assíncronas em JavaScript, é importante considerar a clareza do código, a eficiência de desempenho e a adequação ao contexto específico de cada aplicação. As promises, o `await`, o `fetch` e os métodos de Promise são geralmente as escolhas mais recomendadas para garantir um código claro, legível e eficiente.

## Complementos

[Entendendo promises de uma vez por todas](https://medium.com/trainingcenter/entendendo-promises-de-uma-vez-por-todas-32442ec725c2)