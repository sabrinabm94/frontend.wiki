## Sincrono

É uma função pausada a ser realizada uma requisição, e que só será continuada quando essa requisição feita for finalizada.

```jsx
const fs = require('fs')

const texto = fs.readFileSync('./arquivo.txt')
```

## Assíncrono

É uma forma de realizar funções paralelas, para isso passamos callbacks para a função para que x ação seja executada somente após a finalização da requisição, enquanto seguimos com outras ações da função.

```jsx
const fs = require('fs')

fs.readFile('./arquivo.txt', (err, dados) => {
  if (err) throw new Error(err)
  fs.writeFile('./outroarquivo.txt', dados, (err) => {
    if (err) throw new Error(err)
    outraFuncaoAssincrona((err, dados) => {
      const x = dados.split(',')
      const y = x.map((e) => e.toUpperCase())
      maisUmaFuncaoAssincrona(y, (err, resultado) => {
        // continua
      })
    })
  })
})
```

Entanto vemos acima um exemplo de callback hell, que é um encadeamento de callbacks para funções assíncronas, e para evitar essas situações usamos as promises.

## Promises

É um padrão de desenvolvimento que representa a conclusão de funções assíncronas, que se tornou nativa no JS após o ES6, substituindo os callbacks.

Podemos considerar sua definição como uma promessa de que a requisição vai ser realizada, com sucesso ou não.

### New promise

Há várias formas de criar uma promise, com o new Promise, como o exemplo abaixo:

```jsx
const fs = require('fs')
const { promisify } = require('util')
const readFilePromise = promisify(fs.readFile)
const writeFilePromise = promisify(fs.writeFile)

function outraFuncaoAssincrona (parametro) {
  return new Promise((resolve, reject) => {
    resolve(parametro.split(','))
  })
}

function maisUmaFuncaoAssincrona (parametro) {
  return new Promise((resolve, reject) => {
    // continua
  })
}

readFilePromise('./arquivo.txt')
  .then((err, dados) => {
    writeFilePromise('./outroarquivo.txt', dados)
    return dados
  })
  .then(outraFuncaoAssincrona)
  .then(maisUmaFuncaoAssincrona)
  .catch(console.error)
```

E como a promise trabalha de forma assíncrona, o resto do código vai continuar a ser executado enquanto ela busca seu retorno.

### Função assíncrona

Outra forma de utilizar as promises é definindo uma função como assíncrona, como em qualquer um dos exemplos abaixo, onde a palavra async indica a promise:

```jsx
async function myFunction() {
  return 'Olá, mundo!';
}

const myConstArrowFunction = async () => {
  return 'Olá, mundo!';
}

const myConstFunction = async function() {
  return 'Olá, mundo!';
}
```

**Await**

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

| Observables | Promises |
| --- | --- |
| Emit multiple values over a period of time. | Emit a single value at a time. |
| Are lazy: they’re not executed until we subscribe to them using the subscribe() method. | Are not lazy: execute immediately after creation. |
| Have subscriptions that are cancellable using the unsubscribe() method, which stops the listener from receiving further values. | Are not cancellable. |
| Provide the map for forEach, filter, reduce, retry, and retryWhen operators. | Don’t provide any operations. |
| Deliver errors to the subscribers. | Push errors to the child promises. |

## Complementos

[Entendendo promises de uma vez por todas](https://medium.com/trainingcenter/entendendo-promises-de-uma-vez-por-todas-32442ec725c2)





## Sincrono

É uma função pausada a ser realizada uma requisição, e que só será continuada quando essa requisição feita for finalizada.

```jsx
const fs = require('fs')

const texto = fs.readFileSync('./arquivo.txt')
```

## Assíncrono

É uma forma de realizar funções paralelas, para isso passamos callbacks para a função para que x ação seja executada somente após a finalização da requisição, enquanto seguimos com outras ações da função.

```jsx
const fs = require('fs')

fs.readFile('./arquivo.txt', (err, dados) => {
  if (err) throw new Error(err)
  fs.writeFile('./outroarquivo.txt', dados, (err) => {
    if (err) throw new Error(err)
    outraFuncaoAssincrona((err, dados) => {
      const x = dados.split(',')
      const y = x.map((e) => e.toUpperCase())
      maisUmaFuncaoAssincrona(y, (err, resultado) => {
        // continua
      })
    })
  })
})
```

Entanto vemos acima um exemplo de callback hell, que é um encadeamento de callbacks para funções assíncronas, e para evitar essas situações usamos as promises.

## Promises

É um padrão de desenvolvimento que representa a conclusão de funções assíncronas, que se tornou nativa no JS após o ES6, substituindo os callbacks.

Com o uso das promises, o código acima ficaria mais organizado

```jsx
const fs = require('fs')
const { promisify } = require('util')
const readFilePromise = promisify(fs.readFile)
const writeFilePromise = promisify(fs.writeFile)

function outraFuncaoAssincrona (parametro) {
  return new Promise((resolve, reject) => {
    resolve(parametro.split(','))
  })
}

function maisUmaFuncaoAssincrona (parametro) {
  return new Promise((resolve, reject) => {
    // continua
  })
}

readFilePromise('./arquivo.txt')
  .then((err, dados) => {
    writeFilePromise('./outroarquivo.txt', dados)
    return dados
  })
  .then(outraFuncaoAssincrona)
  .then(maisUmaFuncaoAssincrona)
  .catch(console.error)
```

Com o uso das promises definimos ações futuras para funções que serão executadas no futuro para cada um de seus *Pending, Fulfilled, Rejected e Settled.*

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ea9078c6-a838-4e85-bcae-14d6d44e6b5d/Untitled.png)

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
```

Deve ser passado o observer como objeto para poder utilizar os callbacks do observable, para ser instanciado e executado, o observable precisa user o método subscribe.

## Complementos

[Entendendo promises de uma vez por todas](https://medium.com/trainingcenter/entendendo-promises-de-uma-vez-por-todas-32442ec725c2)