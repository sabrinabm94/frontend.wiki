# NPM
Comandos para de fix para dependências do NPM.

## Instalação legado

```jsx

npm cache clean --force

rm -rf node_modules && package-lock.json

npm install --save --legacy-peer-deps

npm install --force
```

## Atualização

```jsx
npm cache clean --force

npm outdated

rm -rf node_modules && package-lock.json 

npm update --save-dev && npm update --save

npm fund 

npm run build
```

## Instalação

```jsx
npm install --save-dev pacote@ˆ0.00.0
```

## Atualização

```jsx
npm update -g firebase-tools
```

## Remoção

```jsx
npm uninstall nome-do-pacoate
```

## Ver versões do pacote necessárias pelo projeto

```jsx
npm ls webpack
```

## Consertar problemas

### Fix para problemas de memória no node

```jsx
export NODE_OPTIONS="--max-old-space-size=8192"
```

### Fix para Python 2 no Macbook m1

```jsx
cd ingresso-gospel-web/

brew install pyenv

pyenv install 2.7.18

pyenv global 2.7.18

eval "$(pyenv init --path)"

source ~/.zprofile

export CLOUDSDK_PYTHON=/opt/homebrew/bin/python3
```