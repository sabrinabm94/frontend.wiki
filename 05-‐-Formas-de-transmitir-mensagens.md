# 5 - Formas de Transmitir Mensagens

No JavaScript, há várias maneiras de transmitir mensagens e erros durante a execução de um programa. É crucial ter ferramentas adequadas para comunicar informações importantes ao usuário e para os desenvolvedores durante o processo de desenvolvimento e depuração de um aplicativo web.

Neste capítulo, exploraremos algumas das formas mais comuns de transmitir mensagens em JavaScript, desde simples alertas visuais até mensagens detalhadas no console do navegador. Veremos como cada uma dessas técnicas pode ser útil em diferentes cenários de desenvolvimento e como podem melhorar a experiência do usuário e a eficiência do processo de desenvolvimento.

## 5.1 Alert
Como vimos com o exemplo do nosso primeiro código em Javascript no capítulo anterior, o alert é uma função que exibe uma caixa de diálogo na tela do navegador com uma mensagem específica. 

```javascript
alert("Olá, mundo!"); 
//Exibirá uma caixa de diálogo com a mensagem "Olá, mundo!".
````

É útil quando você precisa chamar a atenção do usuário de forma imediata, como para exibir mensagens de boas-vindas, notificações importantes ou solicitar uma ação específica do usuário. No entanto, seu uso excessivo pode ser intrusivo e perturbar a experiência do usuário.

## 5.2 Console
### 5.2.1 Log
O console.log é usado para registrar mensagens no console do navegador. 
Ele é frequentemente usado para depuração e exibição de valores de variáveis.

```javascript
let mensagem = "Esta é uma mensagem de log.";
console.log(mensagem); 
//Imprimirá a mensagem "Esta é uma mensagem de log." no console do navegador.
```
E o resultado no console do navegador fica o seguinte:

![Resultado do console.log](https://github.com/sabrinabm94/javascript/assets/17547039/2a40b6cb-6a7e-4c15-bd33-e6e291385343)

Das formas aqui descritas, é o mais utilizado para depurar código, exibindo valores de variáveis, mensagens de status ou qualquer outra informação útil durante o desenvolvimento. É uma ferramenta valiosa para entender o fluxo de execução do código e identificar possíveis problemas.

### 5.2.2. Warn
O `console.warn` é semelhante ao `console.log`, mas é usado especificamente para mensagens de aviso. 

```javascript
const age = 15;
if (age < 18) {
  console.warn("Atenção: O usuário é menor de idade. Alguns recursos podem estar indisponíveis."); 
//É acionado se a idade do usuário for menor que 18 anos, 
//alertando os desenvolvedores sobre a condição de menoridade 
//do usuário e que alguns recursos podem estar indisponíveis para ele.
}
```
E o resultado no console do navegador fica o seguinte:

![Resultado do console.warn](https://github.com/sabrinabm94/javascript/assets/17547039/afa60f13-a8be-474d-aebf-f8e7bc214830)

É utilizado para registrar avisos no console do navegador durante a execução de um programa JavaScript. Ele é especialmente útil para alertar os desenvolvedores sobre situações potencialmente problemáticas que podem não ser erros graves, mas ainda assim exigem atenção.

### 5.2.3 Error
O `console.error` é semelhante ao `console.log` e o `console.warn`, mas é usado especificamente para mensagens de erro. 
Isso é útil para destacar problemas ou falhas no código.

```javascript
console.error("Ocorreu um erro durante a execução do programa."); 
//Isso exibirá uma mensagem de erro no console do navegador.
```

E o resultado no console do navegador fica o seguinte:

![Resultado do console.error](https://github.com/sabrinabm94/javascript/assets/17547039/7329b8e9-7429-4e15-b1c2-67cdcffb81e3)

É menos utilizado que o `console.log` mas importante para destacar erros críticos no código. Quando ocorre um erro não esperado, o `console.error` fornece uma maneira de registrar informações detalhadas sobre o erro no console do navegador, facilitando a identificação e resolução de problemas.

# 5.3 Throw
Além dessas formas, também podemos usar throw para lançar manualmente erros em JavaScript. 

```javascript
let x = 10;
if (x > 5) {
    throw new Error("O valor de x não pode ser maior que 5."); 
//Lançará um erro com a mensagem "O valor de x não pode ser maior que 5." se o valor de x for maior que 5.
}
```

E o resultado no console do navegador fica o seguinte:

![Resultado do throw](https://github.com/sabrinabm94/javascript/assets/17547039/2b2fbfb5-6bc1-45a2-a01a-22b35e31dcd3)

É usado para lançar manualmente erros no JavaScript, interrompendo a execução normal do programa. Isso é útil quando você detecta uma condição de erro que requer uma ação específica ou quando deseja propagar um erro para ser tratado em um contexto superior. É comumente usado em situações em que o código não pode continuar executando devido a uma condição inesperada e o código deverá ter interrompido pela falta de alguma informação, por exemplo.

Ao compreender essas técnicas de transmissão de mensagens em JavaScript, os desenvolvedores podem melhorar a qualidade e a eficiência de seus aplicativos web. No próximo capítulo, mergulharemos no mundo das variáveis em JavaScript.