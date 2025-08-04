
# 🏎️ F1 API com Fastify

Este projeto é uma API básica construída com [Fastify](https://www.fastify.io/), um framework web rápido para Node.js. Ela expõe dados fictícios de equipes e pilotos de Fórmula 1.

## 🚀 Funcionalidades

- Listagem de equipes
- Listagem de pilotos
- Busca de piloto por ID
- Suporte a CORS (Cross-Origin Resource Sharing)

## 📦 Tecnologias Utilizadas

- [Node.js](https://nodejs.org/)
- [Fastify](https://www.fastify.io/)
- [@fastify/cors](https://github.com/fastify/fastify-cors)

## 📂 Instalação

1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/f1-fastify-api.git
   cd f1-fastify-api
   ```

2. Instale as dependências:
   ```bash
   npm install
   ```

3. Execute a API:
   ```bash
   npm run dev
   ```

## 🌐 Endpoints Disponíveis

| Método | Rota              | Descrição                            |
|--------|-------------------|--------------------------------------|
| GET    | `/teams`          | Lista todas as equipes               |
| GET    | `/drivers`        | Lista todos os pilotos               |
| GET    | `/drivers/:id`    | Retorna um piloto específico por ID  |

### Exemplos de Resposta

#### `GET /teams`
```json
{
  "teams": [
    { "id": 1, "name": "McLaren", "base": "Woking, United Kingdom" },
    { "id": 2, "name": "Mercedes", "base": "Brackley, United Kingdom" },
    { "id": 3, "name": "Red Bull Racing", "base": "Milton Keynes, United Kingdom" }
  ]
}
```

#### `GET /drivers/1`
```json
{
  "driver": {
    "id": 1,
    "name": "Max Verstappen",
    "team": "Red Bull Racing"
  }
}
```

## 🛡️ CORS

O CORS está habilitado para **todas as origens** com:
```ts
origin: "*"
```
Se desejar restringir origens específicas, modifique no `server.register(cors, {...})`.

## 📄 Licença

Este projeto está sob a licença MIT.

---

# 🏎️ F1 API with Fastify

This is a simple API built using [Fastify](https://www.fastify.io/), a fast web framework for Node.js. It provides mock data of Formula 1 teams and drivers.

## 🚀 Features

- List teams
- List drivers
- Get driver by ID
- CORS support

## 📦 Tech Stack

- [Node.js](https://nodejs.org/)
- [Fastify](https://www.fastify.io/)
- [@fastify/cors](https://github.com/fastify/fastify-cors)

## 📂 Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/f1-fastify-api.git
   cd f1-fastify-api
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Run the API:
   ```bash
   npm run dev
   ```

## 🌐 Available Endpoints

| Method | Route           | Description                         |
|--------|------------------|-------------------------------------|
| GET    | `/teams`         | Returns all teams                   |
| GET    | `/drivers`       | Returns all drivers                 |
| GET    | `/drivers/:id`   | Returns a driver by ID              |

### Response Examples

#### `GET /teams`
```json
{
  "teams": [
    { "id": 1, "name": "McLaren", "base": "Woking, United Kingdom" },
    { "id": 2, "name": "Mercedes", "base": "Brackley, United Kingdom" },
    { "id": 3, "name": "Red Bull Racing", "base": "Milton Keynes, United Kingdom" }
  ]
}
```

#### `GET /drivers/1`
```json
{
  "driver": {
    "id": 1,
    "name": "Max Verstappen",
    "team": "Red Bull Racing"
  }
}
```

## 🛡️ CORS

CORS is enabled for **all origins** using:
```ts
origin: "*"
```
If you want to restrict access, configure the `origin` option accordingly.

## 📄 License

This project is licensed under the MIT License.

