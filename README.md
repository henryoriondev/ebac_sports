# EBAC Sports - Redux Toolkit

Projeto desenvolvido como atividade prática do curso Profissão Engenheiro Front-End da EBAC.

## Sobre o Projeto

O objetivo desta atividade foi refatorar a aplicação original, substituindo o gerenciamento de estado baseado em React Hooks por Redux Toolkit.

Além disso, as requisições à API foram migradas para Redux Toolkit Query, centralizando o gerenciamento de dados e melhorando a organização da aplicação.

## Funcionalidades Implementadas

* Listagem de produtos esportivos
* Adição de produtos ao carrinho
* Adição e remoção de favoritos
* Exibição da quantidade de itens favoritos
* Exibição da quantidade de itens no carrinho
* Cálculo automático do valor total do carrinho
* Consumo de API utilizando Redux Toolkit Query
* Gerenciamento global de estado com Redux Toolkit

## Tecnologias Utilizadas

* React
* TypeScript
* Redux Toolkit
* Redux Toolkit Query
* React Redux
* Styled Components
* Create React App

## Conceitos Aplicados

### Redux Toolkit

Implementação de slices para gerenciamento dos estados:

* Carrinho
* Favoritos

### Redux Toolkit Query

Utilização do RTK Query para:

* Buscar produtos da API
* Gerenciar cache automaticamente
* Simplificar requisições HTTP

### React Redux

Utilização dos hooks:

* useSelector
* useDispatch

para leitura e atualização do estado global da aplicação.

## Estrutura do Projeto

```text
src/
│
├── components/
│
├── containers/
│
├── store/
│   ├── reducers/
│   │   ├── carrinho.ts
│   │   └── favoritos.ts
│   │
│   ├── services/
│   │   └── api.ts
│   │
│   └── index.ts
│
├── styles/
│
├── App.tsx
└── index.tsx
```

## Instalação

Clone o repositório:

```bash
git clone https://github.com/henryoriondev/ebac_sports.git
```

Acesse a pasta do projeto:

```bash
cd ebac_sports
```

Instale as dependências:

```bash
npm install
```

## Executando o Projeto

```bash
npm start
```

A aplicação será iniciada em:

```text
http://localhost:3000
```

## Gerando Build de Produção

```bash
npm run build
```

## Objetivos da Atividade

* Migrar o gerenciamento de estado de useState para Redux Toolkit
* Criar slices para gerenciamento de estado
* Implementar Redux Toolkit Query
* Utilizar useSelector
* Utilizar useDispatch
* Reduzir o prop drilling da aplicação

## Autor

Henry Orion Monteiro Machado de Souza

Projeto desenvolvido para fins acadêmicos durante o curso Profissão Engenheiro Front-End da EBAC.
