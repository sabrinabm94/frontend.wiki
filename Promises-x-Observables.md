## Sincrono - sync

É uma função pausada a ser realizada uma requisição, e que só será continuada quando essa requisição feita for finalizada.

```js
function syncFunction(string) {
  return string;
}

const result = syncFunction('Hello world!');
console.log(result); // Returno: Hello world!
```
Neste exemplo, a função syncFunction é síncrona e retorna um texto passado como argumento. Na chamada da função é feita passada o texto 'Olá mundo!' como argumento, e o resultado é armazenado na variável resultado, que é então impressa no console.


## Funções assíncronas - async functions

## Callbacks
É uma forma de realizar funções paralelas, para isso passamos callbacks para a função para que uma ação seja executada somente após a finalização da requisição, enquanto seguimos com outras ações da função.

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
Neste exemplo, a função asyncFunction é assíncrona e retorna o texto 'Olá mundo!'. Utilizamos async antes da palavra-chave function para definir a função como assíncrona. Dentro da função, utilizamos await antes de uma Promise que resolve após 1 segundo, simulando uma operação assíncrona, como uma requisição de rede ou operação de arquivo. Em seguida, retornamos o texto após o tempo de espera.

Na chamada da função, utilizamos .then() para lidar com a Promise retornada pela função assíncrona. Quando a Promise é resolvida, o resultado é impresso no console.

### Callback hell
O callback hell é um encadeamento de callbacks para funções assíncronas, onde quanto mais são alinhados, mais confuso fica o código. 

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

É um padrão de desenvolvimento que representa a conclusão de funções assíncronas, que se tornou nativa no JS após o ES6, substituindo os callbacks.

Podemos considerar sua definição como uma promessa de que a requisição vai ser realizada, com sucesso ou não.

### New promise

Há várias formas de criar uma promise, com o new Promise, como o exemplo abaixo:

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

Ao utilizar Promises, o código se torna mais legível e fácil de manter em comparação com o callback hell. Isso ocorre porque as Promises permitem encadear operações assíncronas de forma clara e concisa, evitando a necessidade de aninhar callbacks um dentro do outro. Isso melhora a compreensão do fluxo do programa e facilita a identificação de erros e problemas de lógica.


### Async

Outra forma de utilizar as promises é definindo uma função como assíncrona, como em qualquer um dos exemplos abaixo, onde a palavra async indica a promise:

```jsx
async function asyncFunction() {
  return 'Hello world!';
}

const constAsyncArrowFunction = async () => {
  return 'Hello world!';
}

const constAsyncFunction = async function() {
  return 'Hello world!';
}
```

### Await

Também é possível utilizar a promise dentro de uma função async para remover sua característica assíncrona utilizando o await, demonstrado no exemplo abaixo:

```jsx
/**
 * Esperamos a requisição de um pokemon com
 * Id 1 terminar.
 */
const pokemon = await fetch('https://pokeapi.co/api/v2/pokemon/1')
  /**
   * Dizemos que esperamos que o resultamos
   * que esperamos é um JSON.
   */
  .then(res => res.json());

/**
 * Conseguimos utilizar os dados da promise logo em seguida
 */
console.log(pokemon.name);
```

É uma forma de fazer uma promise esperar pela execução de outra para então continuar, evitando o paralelismo (de ambas as promises serem executadas em conjunto).

### Fetch

O fetch permite você executar ações baseadas no protocolo HTTP para fazer requisições, sendo a resposta do Fetch uma promise, sendo necessário indicar que você deseja o json (ou xml) do corpo da resposta para filtrar o conteúdo do retorno.

```jsx
/**
 * Criamos uma constante que seu valor
 * está ligado a uma função fetch que
 * nesse exemplo é uma busca na pokeapi
 */
const buscarPokemon = fetch('https://pokeapi.co/api/v2/pomemon/1/');

buscarPokemon
  .then(res => {
    /**
     * Sabendo que o retorno dessa função
     * é um JSON, eu digo, após terminar a
     * execução da promise, transforme o
     * seu resultado em um JSON 
     */
    return res.json();
  })
  .then(res => {
    /**
     * Apenas logando a resposta em formato
     * JSON vindo da promise
     */
    console.log(res);
  });
```

Com o uso das promises definimos ações futuras para funções que serão executadas no futuro para cada um de seus *Pending, Fulfilled, Rejected e Settled.*
![Promises(1)](https://github.com/sabrinabm94/javascript/assets/17547039/7e450500-29bc-4c5d-bd69-f7cf157eb36e)


O Encadeamento das promises por ser feito por meio do then e catch.

O ES9 trouxe o finally que será executado independente da promise ser resolvida ou rejeitada.

```jsx
const p = new Promise((resolve, reject) => {
  if (Math.random() > 0.5) resolve('yay')
  reject('no')
})

p.then(console.log)
.catch(console.error)
.finally(() => console.log('Eu sempre sou executado')
```

### Promise.all

É utilizado para executar uma série de promises e aguardar que todas tenham o seu retorno para então continuar a execução, usado pegar informações de várias apis que não são relacionadas. 

Recebendo um array de promises e executando todas elas, caso todas tenham sucesso o método all terá sucesso, caso uma tenha falha, o método retornará um erro.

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

### Promise.allSettled

Chegou com o ES8, para executar um array de promises paralelas mas que retornasse o resultado de todas elas e não somente ou erro ou os sucessos, e sim ambos.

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

### Promise.race

Recebe um array de promises e executa todos o mesmo tempo, a primeira destas que tiver retorno, será o retorno do método.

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

## Observable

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