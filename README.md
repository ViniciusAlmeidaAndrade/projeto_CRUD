# CRUD de Projetos - LTD

API REST em FastAPI, com frontend estático, para cadastrar e gerenciar projetos. O acesso às rotas é protegido por autenticação JWT.

**Stack:** Python, FastAPI, SQLAlchemy, PostgreSQL, Alembic, JWT, HTML/CSS/JavaScript

## Funcionalidades

- Login com JWT; todas as rotas do CRUD exigem autenticação
- Criar, listar, visualizar, editar e excluir projetos
- Redirecionamento para o login quando o token expira ou é inválido
- Migrations versionadas com Alembic
- Documentação interativa da API (Swagger UI)

## Estrutura

```
projeto_CRUD/
├── alembic/            # migrations
├── backend/            # API FastAPI
├── frontend/           # páginas estáticas (login, listagem, detalhes, formulário)
├── .env.example        # modelo das variáveis de ambiente
├── alembic.ini
├── requirements.txt
└── LICENSE
```

## Como rodar

**Pré-requisitos:** Python 3.10+, PostgreSQL e Git.

1. Clone o repositório e entre na pasta:
   ```bash
   git clone https://github.com/ViniciusAlmeidaAndrade/projeto_CRUD.git
   cd projeto_CRUD
   ```

2. Crie e ative o ambiente virtual:
   ```bash
   python -m venv venv
   source venv/bin/activate      # Windows: venv\Scripts\activate
   ```

3. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```

4. Crie o banco no PostgreSQL:
   ```sql
   CREATE DATABASE projetos_db;
   ```

5. Configure as variáveis de ambiente:
   ```bash
   cp .env.example .env          # Windows: copy .env.example .env
   ```
   Edite o `.env` com os dados do seu PostgreSQL. Exemplo de conexão:
   ```
   DATABASE_URL=postgresql+psycopg2://USUARIO:SENHA@localhost/projetos_db
   ```

6. Aplique as migrations (na raiz do projeto):
   ```bash
   alembic upgrade head
   ```

7. Inicie a API:
   ```bash
   cd backend
   uvicorn main:app --reload
   ```

A documentação interativa fica em http://127.0.0.1:8000/docs

## Frontend

O frontend são arquivos estáticos. Com a API rodando, abra `frontend/login.html` no navegador.

| Página | Função |
|---|---|
| `login.html` | Autenticação (o token fica no `localStorage`) |
| `index.html` | Lista de projetos e exclusão |
| `detalhes.html` | Detalhes de um projeto |
| `form.html` | Criar e editar projetos |

## Autenticação

O login gera um token JWT, que o frontend envia nas requisições às rotas protegidas.

Usuário de teste para **desenvolvimento local** (não use em produção):

- E-mail: `admin@exemplo.com`
- Senha: `admin`

## Limitações e próximos passos

- O token fica no `localStorage`, o que o deixa exposto a ataques XSS. É uma simplificação deste projeto de estudo.
- Ainda não há testes automatizados, CI nem deploy.
- Próximos passos: testes com pytest, CI com GitHub Actions, deploy com demo pública e criação do usuário inicial por script, sem credencial no README.

## Licença

MIT
