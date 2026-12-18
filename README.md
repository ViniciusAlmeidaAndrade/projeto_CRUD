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
   CREATE DATABASE projeto_crud_db;
   ```

5. Configure as variáveis de ambiente:
   ```bash
   cp .env.example .env          # Windows: copy .env.example .env
   ```
   Preencha o `.env`:
   ```
   SECRET_KEY=<chave-aleatória>
   ALGORITHM=<algoritmo-do-JWT>
   ACCESS_TOKEN_EXPIRE_MINUTES=30
   ```
   Para gerar uma `SECRET_KEY`:
   ```bash
   python -c "import secrets; print(secrets.token_hex(32))"
   ```

6. Configure a conexão do Alembic. No `alembic.ini`, ajuste a linha abaixo com o seu usuário e a sua senha do PostgreSQL (**não faça commit** desse ajuste):
   ```
   sqlalchemy.url = postgresql://USUARIO:SENHA@localhost/projeto_crud_db
   ```
   Aplique as migrations, na raiz do projeto:
   ```bash
   alembic upgrade head
   ```

7. [Se o app tiver string de conexão própria, informe aqui: "Ajuste também a conexão em `backend/NOME_DO_ARQUIVO.py` com os mesmos dados."]

8. Crie o seu usuário (veja a seção **Criando o primeiro usuário**).

9. Inicie a API:
   ```bash
   cd backend
   uvicorn main:app --reload
   ```

A documentação interativa fica em http://127.0.0.1:8000/docs

## Criando o primeiro usuário

O projeto não traz usuário padrão: o primeiro é inserido manualmente no banco, com a senha em hash (bcrypt).

1. Gere o hash da senha que você escolher (com o ambiente virtual ativo):
   ```bash
   python -c "from passlib.context import CryptContext; print(CryptContext(schemes=['bcrypt']).hash('SUA_SENHA'))"
   ```

2. Insira o usuário no PostgreSQL (por exemplo, no pgAdmin ou no `psql`), com o hash gerado:
   ```sql
   INSERT INTO users (name, email, password, active, admin)
   VALUES ('Seu Nome', 'seu-email@exemplo.com', 'HASH_GERADO', true, true);
   ```

3. Faça login no frontend com esse e-mail e a senha escolhida.

## Frontend

O frontend são arquivos estáticos. Com a API rodando, abra `frontend/login.html` no navegador.

| Página | Função |
|---|---|
| `login.html` | Autenticação (o token fica no `localStorage`) |
| `index.html` | Lista de projetos e exclusão |
| `detalhes.html` | Detalhes de um projeto |
| `form.html` | Criar e editar projetos |

## Autenticação

O login gera um token JWT, que o frontend envia nas requisições às rotas protegidas. Se o token expirar ou for inválido, o usuário volta para a página de login.

## Limitações e próximos passos

- O token fica no `localStorage`, o que o deixa exposto a ataques XSS. É uma simplificação deste projeto de estudo.
- A URL do banco ainda é configurada em arquivos de código, e não pelo `.env`.
- Ainda não há rota ou script para criar usuários, testes automatizados, CI nem deploy.
- Próximos passos: ler a conexão com o banco do `.env`, script de criação do primeiro usuário, testes com pytest, CI com GitHub Actions e deploy com demo pública.

## Licença

MIT
