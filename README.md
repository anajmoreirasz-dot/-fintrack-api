# 💰 FinTrack API

API REST para controle financeiro pessoal, criada como projeto de portfólio para demonstrar conhecimentos em **backend, banco de dados, autenticação, APIs REST e TypeScript**.

## 🚀 Tecnologias

- Node.js
- TypeScript
- Express
- PostgreSQL
- Prisma ORM
- JWT
- Zod
- Docker

## ✨ Funcionalidades

- Cadastro e login de usuários
- Autenticação com JWT
- Criação e consulta de categorias
- Registro de receitas e despesas
- Filtro de transações por tipo
- Exclusão de transações
- Dashboard com receitas, despesas, saldo e quantidade de lançamentos
- Banco PostgreSQL executado via Docker
- Validação de dados com Zod

## 🧠 O que este projeto demonstra

Este projeto foi pensado para mostrar competências importantes para uma vaga de estágio/júnior em desenvolvimento backend:

- construção de uma API REST
- modelagem relacional
- relacionamento entre tabelas
- autenticação e autorização
- uso de ORM
- validação de entrada
- organização de código por responsabilidades
- uso de variáveis de ambiente
- containerização do banco de dados

## 📁 Estrutura

```text
src/
├── lib/
│   └── prisma.ts
├── middleware/
│   └── auth.ts
├── routes/
│   ├── auth.ts
│   ├── categories.ts
│   ├── dashboard.ts
│   └── transactions.ts
└── server.ts
prisma/
└── schema.prisma
```

## ⚙️ Como executar

### 1. Instale as dependências

```bash
npm install
```

### 2. Crie o arquivo `.env`

Copie `.env.example` para `.env`.

### 3. Suba o PostgreSQL

```bash
docker compose up -d
```

### 4. Gere o Prisma Client

```bash
npx prisma generate
```

### 5. Crie as tabelas

```bash
npx prisma migrate dev --name init
```

### 6. Inicie a API

```bash
npm run dev
```

A API ficará disponível em:

`http://localhost:3333`

Teste:

`GET /health`

## 🔐 Principais endpoints

| Método | Endpoint | Descrição |
|---|---|---|
| POST | `/auth/register` | Criar usuário |
| POST | `/auth/login` | Fazer login |
| GET | `/categories` | Listar categorias |
| POST | `/categories` | Criar categoria |
| GET | `/transactions` | Listar transações |
| POST | `/transactions` | Criar transação |
| DELETE | `/transactions/:id` | Excluir transação |
| GET | `/dashboard/summary` | Consultar resumo financeiro |
| GET | `/health` | Verificar status da API |

## 🧪 Exemplo de cadastro

```json
{
  "name": "Ana Julia",
  "email": "ana@email.com",
  "password": "123456"
}
```

## 🛡️ Segurança

As senhas não são armazenadas em texto puro. O projeto utiliza `bcryptjs` para hashing e JWT para autenticação.

> Para produção, use uma chave JWT forte e variáveis de ambiente seguras.

## 📌 Próximos passos

- [ ] Documentação com Swagger/OpenAPI
- [ ] Paginação de transações
- [ ] Atualização de lançamentos
- [ ] Relatórios mensais
- [ ] Testes automatizados
- [ ] Frontend em React
- [ ] Deploy da API
- [ ] CI/CD com GitHub Actions

## 👩‍💻 Autora

**Ana Julia Moreira**

Projeto desenvolvido para portfólio acadêmico e profissional na área de Sistemas de Informação, com foco em backend e banco de dados.
