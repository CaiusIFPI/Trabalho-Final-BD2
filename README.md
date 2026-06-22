# Sistema de Berçário

Trabalho Final de **Banco de Dados II** (IFPI) — **Questão 1**.

Sistema web para informatizar as operações de um berçário. Conforme o enunciado,
**todas as operações de CRUD e as regras de negócio estão codificadas no banco de
dados**, usando **STORED FUNCTIONS**, **STORED PROCEDURES** e **TRIGGERS** do
PostgreSQL. A aplicação apenas chama esses objetos.

---

## 1. Enunciado (Questão 1)

> Um berçário deseja informatizar suas operações. Quando um bebê nasce,
> deseja-se armazenar número do registro, nome, data do nascimento, peso,
> altura, mãe e o médico que fez seu parto. Para as mães, deseja-se manter um
> controle, armazenando informações como: CPF, nome, endereço, telefone e data
> de nascimento. Para os médicos, é importante saber: CRM, CPF, nome, telefone e
> especialidade. Cada especialidade possui código e descrição.

---

## 2. Como o trabalho atende ao enunciado

| Exigência | Implementação |
|---|---|
| CRUD codificado no banco | `STORED FUNCTIONS` (listar/inserir) e `STORED PROCEDURES` (atualizar/excluir) — ver [`app/schema.sql`](app/schema.sql) |
| Regras de negócio no banco | `TRIGGERS` (validações e proteção de exclusão) |
| Sem ORM | A aplicação executa apenas SQL (`SELECT ... funcao()` e `CALL procedimento()`) via `psycopg2` |
| Sistema web | API FastAPI + interface HTML/CSS/JS |

---

## 3. Tecnologias

| Camada | Tecnologia |
|---|---|
| Banco de dados | PostgreSQL 16 |
| Backend / API | FastAPI + Uvicorn |
| Driver | psycopg2 (sem ORM) |
| Frontend | HTML + CSS + JavaScript |
| Execução | Docker Compose (banco + aplicação) |

---

## 4. Estrutura do projeto

```
.
├── app/                  Aplicação (backend)
│   ├── __init__.py
│   ├── schema.sql        Tabelas, FUNCTIONS, PROCEDURES e TRIGGERS
│   ├── database.py       Conexão e chamadas às functions/procedures
│   └── main.py           API FastAPI (rotas geradas por configuração)
├── web/                  Interface web (frontend)
│   ├── index.html
│   ├── css/style.css
│   └── js/app.js
├── Dockerfile            Imagem da aplicação
├── docker-compose.yml    Orquestra PostgreSQL + aplicação
├── run.py                Sobe o servidor (usado dentro do contêiner)
├── requirements.txt
└── README.md
```

---

## 5. Modelo de dados

Definido em [`app/schema.sql`](app/schema.sql).

### especialidade
| Coluna | Tipo | Restrição |
|---|---|---|
| `codigo` | SERIAL | PK |
| `descricao` | TEXT | NOT NULL |

### mae
| Coluna | Tipo | Restrição |
|---|---|---|
| `cpf` | TEXT | PK |
| `nome` | TEXT | NOT NULL |
| `endereco` | TEXT | |
| `telefone` | TEXT | |
| `data_nascimento` | DATE | NOT NULL |

### medico
| Coluna | Tipo | Restrição |
|---|---|---|
| `crm` | TEXT | PK |
| `cpf` | TEXT | NOT NULL |
| `nome` | TEXT | NOT NULL |
| `telefone` | TEXT | |
| `especialidade_codigo` | INTEGER | NOT NULL, FK → `especialidade(codigo)` |

### bebe
| Coluna | Tipo | Restrição |
|---|---|---|
| `registro` | SERIAL | PK |
| `nome` | TEXT | NOT NULL |
| `data_nascimento` | DATE | NOT NULL |
| `peso` | NUMERIC(5,3) | NOT NULL |
| `altura` | NUMERIC(5,2) | NOT NULL |
| `mae_cpf` | TEXT | NOT NULL, FK → `mae(cpf)` |
| `medico_crm` | TEXT | NOT NULL, FK → `medico(crm)` |

---

## 6. Objetos do banco

### 6.1 Stored Functions (leitura e inserção)

Para cada tabela `<t>` (`especialidade`, `mae`, `medico`, `bebe`):

| Função | Retorno | Descrição |
|---|---|---|
| `<t>_listar()` | `SETOF <t>` | Retorna todos os registros |
| `<t>_inserir(...)` | PK gerada | Insere e devolve a chave do novo registro |

### 6.2 Stored Procedures (alteração e remoção)

| Procedure | Descrição |
|---|---|
| `<t>_atualizar(pk, ...)` | Atualiza o registro identificado pela chave |
| `<t>_excluir(pk)` | Remove o registro identificado pela chave |

### 6.3 Triggers (regras de negócio)

| Trigger | Evento | Regra |
|---|---|---|
| `bebe_valida_trigger` | BEFORE INSERT/UPDATE em `bebe` | peso > 0, altura > 0 e data de nascimento não futura |
| `mae_protege_delete_trigger` | BEFORE DELETE em `mae` | impede excluir mãe que possua bebês |
| `medico_protege_delete_trigger` | BEFORE DELETE em `medico` | impede excluir médico com partos registrados |
| `especialidade_protege_delete_trigger` | BEFORE DELETE em `especialidade` | impede excluir especialidade com médicos vinculados |

As violações usam `RAISE EXCEPTION`; a mensagem do banco é repassada à interface.

---

## 7. API REST

As rotas são geradas a partir da configuração `ENTITIES` em
[`app/main.py`](app/main.py), evitando repetição. Cada rota apenas invoca a
function/procedure correspondente no banco. Para cada entidade `<e>`
(`especialidades`, `maes`, `medicos`, `bebes`):

| Método | Rota | Objeto chamado no banco |
|---|---|---|
| `GET` | `/api/<e>` | `SELECT * FROM <t>_listar()` |
| `POST` | `/api/<e>` | `SELECT <t>_inserir(...)` |
| `PUT` | `/api/<e>/{chave}` | `CALL <t>_atualizar(...)` |
| `DELETE` | `/api/<e>/{chave}` | `CALL <t>_excluir(...)` |

Erros do banco (validações de trigger e violações de integridade) retornam
**HTTP 400** com a mensagem no campo `detail`. Documentação interativa do
FastAPI em `/docs`.

---

## 8. Interface web

Página única servida em `/` ([`web/index.html`](web/index.html)). Recursos:

- Menu lateral com as quatro entidades e contagem de registros.
- Formulário de cadastro/edição (mãe, médico e especialidade são escolhidos em
  listas suspensas).
- Tabela com os registros e ações de editar/excluir.
- Notificações de sucesso/erro e confirmação antes de excluir.

---

## 9. Como executar (Docker Compose)

Pré-requisito: **Docker Desktop** instalado e em execução.

```bash
docker compose up --build
```

Esse comando sobe dois contêineres:

1. **db** — PostgreSQL 16 (porta `5432`).
2. **app** — a aplicação FastAPI (porta `8000`), que aguarda o banco ficar
   saudável, cria automaticamente as tabelas/functions/procedures/triggers e
   passa a atender requisições.

Acesse **http://127.0.0.1:8000**.

Para parar:

```bash
docker compose down
```

Para apagar também os dados do banco (volume):

```bash
docker compose down -v
```

---

## 10. Execução alternativa (app local + banco no Docker)

Caso prefira rodar a aplicação fora do contêiner (ex.: desenvolvimento):

```bash
docker compose up db
pip install -r requirements.txt
python -m uvicorn app.main:app --reload
```

A aplicação lê a conexão da variável `DATABASE_URL`. Valor padrão usado fora do
Docker:

```
postgresql://postgres:postgres@localhost:5432/bercario
```

| Variável | Padrão | Descrição |
|---|---|---|
| `DATABASE_URL` | `postgresql://postgres:postgres@localhost:5432/bercario` | String de conexão do PostgreSQL |

---

## 11. Verificação realizada

- Schema validado com o parser oficial do PostgreSQL (`libpg_query`).
- Assinaturas das 16 functions/procedures conferidas contra a aplicação
  (tipo e número de parâmetros).
- Importação da API e geração das chamadas SQL validadas.
- Execução de ponta a ponta ocorre ao subir o `docker compose`.
