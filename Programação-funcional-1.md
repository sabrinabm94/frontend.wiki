Utilizado para manipular dados de um array, retornando um novo array com os resultados, não modificando o conteúdo do array original.

## Filter (buscar)

Busca num array pela informação desejada retornando os valores encontrados

```jsx
const prices = [
"R$ 100", "R$ 200", "accounts", "R$ 500", "data"];

const pricesFiltered = prices.filter(price => price.includes("R$"));

console.log(pricesFiltered);
//"R$ 100", "R$ 200", "R$ 500"
```

## Map (manipular)

É usado para manipular o conteúdo de um array.

```jsx
const prices = [
"R$ 100", "R$ 200", "accounts", "R$ 500", "data"];

const pricesFiltered = prices.filter(price => price.includes("R$"));

const pricesMapped = pricesFiltered .map(function(price) {
return price.replace('R$ ', '') + ',00';
}
);

console.log(pricesMapped );
//"100.00", "200.00", "500.00"
```

## Reduce (valor único)

É usado para retornar um valor único resultante de uma manipulação de array.