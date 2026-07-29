# API de Cadastros

API RESTful para cadastro de usuários e produtos, com autenticação por token. Desenvolvida com Python, Django REST Framework e MySQL.

## Funcionalidades

- Cadastro público de usuários
- Login com autenticação por token
- CRUD completo de produtos (criar, listar, editar, excluir)
- Rotas protegidas por autenticação (exceto cadastro e login)

## Tecnologias utilizadas

- Python
- Django
- Django REST Framework
- MySQL
- python-decouple (variáveis de ambiente)

## Pré-requisitos

- Python 3.10+ instalado
- MySQL Server instalado e rodando
- Git instalado

## Como rodar o projeto localmente

### 1. Clone o repositório

```bash
git clone https://github.com/PaNiiCz/api_cadastros.git
cd PROJETO_API
```

### 2. Crie e ative um ambiente virtual

```bash
python -m venv venv
```

Windows:
```bash
venv\Scripts\Activate.ps1
```

Linux/Mac:
```bash
source venv/bin/activate
```

### 3. Instale as dependências

```bash
pip install -r requirements.txt
```

### 4. Configure o banco de dados

Crie um banco no MySQL:

```sql
CREATE DATABASE api_cadastros_db CHARACTER SET utf8mb4;
```

### 5. Configure as variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto com o seguinte conteúdo:

### 6. Rode as migrações

```bash
python manage.py migrate
```

### 7. Crie um superusuário (opcional, para acessar o admin)

```bash
python manage.py createsuperuser
```

### 8. Inicie o servidor

```bash
python manage.py runserver
```

O projeto estará disponível em `http://127.0.0.1:8000/`

## Rotas da API

| Método | Rota | Descrição | Autenticação |
|--------|------|-----------|---------------|
| POST | `/api/usuarios/cadastro/` | Cadastra um novo usuário | Não |
| POST | `/api/usuarios/login/` | Login, retorna token | Não |
| GET | `/api/produtos/` | Lista todos os produtos | Sim |
| POST | `/api/produtos/` | Cria um novo produto | Sim |
| GET | `/api/produtos/{id}/` | Detalha um produto específico | Sim |
| PATCH | `/api/produtos/{id}/` | Edita um produto | Sim |
| DELETE | `/api/produtos/{id}/` | Exclui um produto | Sim |

## Autenticação

Após o login, use o token retornado no header das requisições protegidas:

## Exemplo de uso

**Cadastro:**
```json
POST /api/usuarios/cadastro/
{
    "username": "usuario1",
    "password": "SenhaForte123!",
    "email": "usuario1@teste.com"
}
```

**Login:**
```json
POST /api/usuarios/login/
{
    "username": "usuario1",
    "password": "SenhaForte123!"
}
```

**Criar produto** (com header `Authorization: Token <token>`):
```json
POST /api/produtos/
{
    "nome": "Notebook",
    "descricao": "Notebook Dell Inspiron",
    "preco": 3500.00,
    "quantidade_estoque": 10
}
```

## Autor

Desenvolvido por Rhuan Garcia.