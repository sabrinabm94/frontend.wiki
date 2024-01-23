É uma forma de compartilhar informações entre arquivos, onde todos os arquivos que importarem o modulo poderão usar suas funções. Cada arquivo de módulo poderá ter somente uma exportação padrão.

```jsx
const module = () => {
	log() {
		console.log("A module");

	};
};

export default module;
```

```jsx
import module from "./module.ts";

module.log("Hello");

```