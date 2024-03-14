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

É uma técnica de compartilhamento de dados, podendo ser considerado uma evolução de uma promise.

Suas vantagens comparadas aos promises podem ser vistas abaixo:

| Observables | Promises |
| --- | --- |
| Emit multiple values over a period of time. | Emit a single value at a time. |
| Are lazy: they’re not executed until we subscribe to them using the subscribe() method. | Are not lazy: execute immediately after creation. |
| Have subscriptions that are cancellable using the unsubscribe() method, which stops the listener from receiving further values. | Are not cancellable. |
| Provide the map for forEach, filter, reduce, retry, and retryWhen operators. | Don’t provide any operations. |
| Deliver errors to the subscribers. | Push errors to the child promises. |

As observables tem 3 callbacks, complete, next e error.

```jsx
oneFunction = new Observable((observer) => {
    observer.next('1');
    observer.next('2');
		observer.error('ERRO!');
  });

this.oneFunction.subscribe();
this.oneFunction.unsubscribe(); //lembre-se de sempre unsubscribe o observable após ser utilizado, para evitar problemas de performance, por exemplo, ao ser destruido o componente ou serviço.
```

Deve ser passado o observer como objeto para poder utilizar os callbacks do observable, para ser instanciado e executado, o observable precisa user o método subscribe.



## Complementos

[Entendendo promises de uma vez por todas](https://medium.com/trainingcenter/entendendo-promises-de-uma-vez-por-todas-32442ec725c2)