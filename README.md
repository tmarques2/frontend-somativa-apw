# THAIFLIX

<div align="center">

Interface web responsiva para descobrir filmes, consultar detalhes e salvar favoritos.

[Acessar aplicação](https://front-integrador-atlaslab.netlify.app/)

![Vue.js](https://img.shields.io/badge/Vue.js-3-42b883?style=for-the-badge&logo=vuedotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646cff?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38bdf8?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Pinia](https://img.shields.io/badge/Pinia-yellow?style=for-the-badge&logo=pinia&logoColor=1f2937)

</div>

## Sobre o projeto

O **THAIFLIX** é o frontend de uma aplicação de catálogo de filmes criada com Vue 3. Ele oferece uma experiência de streaming moderna, com autenticação, catálogo pesquisável, filtros por gênero e uma lista pessoal de favoritos.

## Funcionalidades

- Cadastro e login de usuários
- Sessão autenticada com token JWT
- Proteção de rotas privadas
- Catálogo de filmes integrado à API
- Pesquisa por título
- Filtro por gênero
- Carrossel de destaques
- Página de detalhes dos filmes
- Adição e remoção de favoritos
- Interface responsiva para desktop e dispositivos móveis
- Estados de carregamento e feedback de erros

## Tecnologias

| Categoria | Tecnologia |
| --- | --- |
| Interface | Vue 3 + Composition API |
| Build | Vite |
| Roteamento | Vue Router |
| Estado | Pinia |
| Estilização | Tailwind CSS 4 |
| Requisições HTTP | Axios |
| Testes unitários | Vitest + Vue Test Utils |
| Testes E2E | Playwright |

## Rotas

| Rota | Descrição | Acesso |
| --- | --- | --- |
| `/login` | Autenticação do usuário | Público |
| `/cadastro` | Criação de conta | Público |
| `/` | Página inicial | Autenticado |
| `/catalogo` | Catálogo, busca e filtros | Autenticado |
| `/detalhes` | Informações de um filme | Autenticado |
| `/favoritos` | Filmes favoritados pelo usuário | Autenticado |

## Pré-requisitos

- Node.js `22.18+` ou `24.12+`
- npm

## Instalação

Clone o repositório e instale as dependências:

```powershell
git clone https://github.com/tmarques2/frontend-somativa-apw.git
cd frontend-somativa-apw
npm ci
```

## Configuração da API

Por padrão, o frontend utiliza:

```text
https://backend-somativa-apw-production.up.railway.app/api/
```

Para usar outro backend, crie um arquivo `.env.local` na raiz do projeto:

```env
VITE_API_BASE_URL=http://localhost:8000/api/
```

> Reinicie o servidor de desenvolvimento depois de alterar variáveis com o prefixo `VITE_`.

## Executando o projeto

Inicie o servidor de desenvolvimento:

```powershell
npm run dev
```

A aplicação ficará disponível no endereço exibido pelo Vite, normalmente em `http://localhost:5173`.

## Scripts disponíveis

| Comando | Descrição |
| --- | --- |
| `npm run dev` | Inicia o servidor de desenvolvimento |
| `npm run build` | Gera o build de produção em `dist/` |
| `npm run preview` | Serve localmente o build de produção |
| `npm test` | Executa os testes unitários |
| `npm run test:watch` | Executa os testes unitários em modo watch |
| `npm run test:e2e` | Executa os testes E2E com Playwright |

## Testes

### Testes unitários

```powershell
npm test
```

Para acompanhar as alterações:

```powershell
npm run test:watch
```

### Testes end-to-end

Na primeira execução, instale o navegador do Chromium:

```powershell
npx playwright install chromium
```

Em seguida, execute:

```powershell
npm run test:e2e
```

O Playwright inicia automaticamente o frontend em `http://127.0.0.1:4178`.

## Build de produção

Gere os arquivos otimizados:

```powershell
npm run build
```

Visualize o build localmente:

```powershell
npm run preview
```

Os arquivos finais serão criados na pasta `dist/`.

## Estrutura do projeto

```text
frontend-somativa-apw/
├── e2e/                 # Cenários de testes end-to-end
├── public/              # Arquivos públicos estáticos
├── src/
│   ├── assets/          # Imagens e vídeos
│   ├── components/      # Componentes reutilizáveis
│   ├── router/          # Configuração das rotas
│   ├── services/        # Cliente Axios da API
│   ├── stores/          # Estado e regras de autenticação/favoritos
│   ├── utils/           # Funções auxiliares
│   ├── views/           # Páginas da aplicação
│   ├── App.vue
│   ├── main.js
│   └── style.css
├── package.json
├── playwright.config.js
└── vite.config.js
```

## Backend

Este projeto depende da API Django configurada no endereço padrão. Também é possível utilizar o backend local:

```powershell
cd ..\backend-somativa-apw
.\venv\Scripts\python.exe manage.py runserver
```

Depois, configure `VITE_API_BASE_URL` para apontar ao servidor local.

---

<div align="center">

Desenvolvido para o projeto somativo APW.

</div>
