# Rota — Escolha seu caminho em JavaScript

Projeto de estudo de **rotas com React Router**. A página inicial pergunta "Escolha seu caminho em JavaScript" e leva a duas páginas: **Front-end** (React.js) e **Back-end** (Node.js), cada uma com um resumo da tecnologia, um link para o guia da DevMedia e um botão para voltar.

![React](https://img.shields.io/badge/React-17-61DAFB?logo=react&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-6-CA4245?logo=reactrouter&logoColor=white)
![Create React App](https://img.shields.io/badge/Create_React_App-4-09D3AC?logo=createreactapp&logoColor=white)

## Status

⚠️ **Sem deploy e sem manutenção ativa.** Projeto antigo (Create React App + React 17), feito como exercício de rotas.

### Sobre o build

O `package.json` tem os scripts normais do CRA (`start`, `build`, `test`), mas o build **não roda direto no estado atual**: o comando `npm run build` falha com `react-scripts: Permission denied`, porque o `node_modules` commitado no repositório perdeu a permissão de execução dos binários.

Testado neste ambiente (Node 24), o build **conclui** contornando o binário direto:

```bash
NODE_OPTIONS=--openssl-legacy-provider node node_modules/react-scripts/bin/react-scripts.js build
```

O ideal seria clonar o repositório sem o `node_modules` commitado e rodar `npm install` do zero — veja a observação abaixo.

## Como rodar

```bash
# 1. Instale as dependências (de preferência após remover o node_modules commitado)
npm install

# 2. Rode em desenvolvimento
npm start

# 3. Acesse
# http://localhost:3000
```

Se o `npm start` falhar com o mesmo erro de permissão do build, use o mesmo contorno:

```bash
NODE_OPTIONS=--openssl-legacy-provider node node_modules/react-scripts/bin/react-scripts.js start
```

## Rotas

| Rota | Página |
| ---- | ------ |
| `/` | Página inicial — escolha entre Front-end e Back-end |
| `/front-end` | React.js — resumo + link para o guia da DevMedia |
| `/back-end` | Node.js — resumo + link para o guia da DevMedia |

## Stack

- **React 17** + **Create React App** (react-scripts 4.0.3)
- **react-router-dom 6** — rotas (`BrowserRouter`, `Routes`, `Route`)

## Estrutura

```
src/
├── App.js               # renderiza as rotas
├── Rotas/index.js       # definição das rotas (/ , /front-end, /back-end)
├── componentes/
│   └── BotaoVoltar/     # botão "Voltar" das páginas internas
├── paginas/
│   ├── PaginaInicial/   # escolha do caminho (Front-end / Back-end)
│   ├── PaginaFrontEnd/  # sobre React.js
│   └── PaginaBackEnd/   # sobre Node.js
└── index.js
```

> **Observação:** este repositório tem o `node_modules` commitado (~40 mil arquivos, ~290 MB) e arquivos duplicados na raiz (`App.js`, `componentes/`) fora de `src/` — restos de uma estrutura antiga. O `node_modules` não deveria estar versionado; o ideal é removê-lo do Git (com `git rm -r --cached node_modules`) e manter só o `.gitignore`, mas isso não foi feito aqui para não reescrever o histórico do repositório.
