# Order API

API REST para gerenciamento de pedidos, desenvolvida com Node.js, Express e PostgreSQL.

## Sobre o projeto

Este projeto foi desenvolvido para realizar o gerenciamento de pedidos por meio de uma API REST.
A aplicação permite criar, consultar, listar, atualizar e remover pedidos, além de fazer o mapeamento dos dados recebidos para o formato utilizado internamente na aplicação e no banco de dados.

## Funcionalidades

- Criar pedido
- Buscar pedido por número
- Listar pedidos
- Atualizar pedido
- Deletar pedido

## Tecnologias utilizadas

- Node.js
- Express
- PostgreSQL
- pg
- dotenv
- cors
- nodemon

## Estrutura do projeto

~~~bash
order-api
├─ src
│  ├─ app.js
│  ├─ server.js
│  ├─ db.js
│  ├─ routes
│  │  └─ orderRoutes.js
│  ├─ controllers
│  │  └─ orderController.js
│  ├─ services
│  │  └─ orderService.js
│  └─ utils
│     └─ orderMapper.js
├─ .env
├─ .gitignore
├─ init.sql
├─ package.json
├─ package-lock.json
└─ README.md
~~~

## Como executar o projeto

### 1. Instalar as dependências

Dentro da pasta do projeto, execute:

~~~bash
npm install
~~~

Se estiver usando PowerShell e ocorrer bloqueio, execute:

~~~bash
npm.cmd install
~~~

### 2. Criar o banco de dados

Crie um banco PostgreSQL com o nome:

~~~text
order_db
~~~

### 3. Criar a tabela

Execute o script `init.sql` no banco criado.

~~~sql
CREATE TABLE IF NOT EXISTS orders (
    id SERIAL PRIMARY KEY,
    order_id VARCHAR(255) UNIQUE NOT NULL,
    value NUMERIC(12,2) NOT NULL,
    creation_date TIMESTAMP NOT NULL,
    items JSONB NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
~~~

### 4. Configurar a conexão com o banco

A conexão com o banco está definida no arquivo `src/db.js`.

### 5. Iniciar a aplicação

Execute:

~~~bash
npm run dev
~~~

Se estiver usando PowerShell:

~~~bash
npm.cmd run dev
~~~

A API será iniciada na porta `3000`.

## URL base

~~~text
http://localhost:3000
~~~

## Endpoints

### Verificar se a API está online

**GET**

~~~text
/
~~~

### Criar pedido

**POST**

~~~text
/api/order
~~~

### Buscar pedido por número

**GET**

~~~text
/api/order/:orderId
~~~

### Listar pedidos

**GET**

~~~text
/api/order/list
~~~

### Atualizar pedido

**PUT**

~~~text
/api/order/:orderId
~~~

### Remover pedido

**DELETE**

~~~text
/api/order/:orderId
~~~

## Exemplo de requisição para criar pedido

~~~json
{
  "numeroPedido": "v10089015vdb-01",
  "valorTotal": 10000,
  "dataCriacao": "2023-07-19T12:24:11.5299601+00:00",
  "items": [
    {
      "idItem": "2434",
      "quantidadeItem": 1,
      "valorItem": 1000
    }
  ]
}
~~~

## Exemplo de resposta

~~~json
{
  "message": "Pedido criado com sucesso.",
  "data": {
    "id": 1,
    "orderId": "v10089015vdb-01",
    "value": 10000,
    "creationDate": "2023-07-19T15:24:11.529Z",
    "items": [
      {
        "productId": 2434,
        "quantity": 1,
        "price": 1000
      }
    ],
    "createdAt": "2026-03-10T00:00:00.000Z"
  }
}
~~~

## Observações

- A API faz o mapeamento dos campos recebidos para o formato utilizado internamente na aplicação.
- Os testes dos endpoints foram realizados no Postman.
- O projeto foi organizado em rotas, controllers, services e utils para facilitar a manutenção e o entendimento do código.