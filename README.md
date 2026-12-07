# Sistema Acadêmico DS II

Sistema acadêmico desenvolvido durante as aulas da disciplina **Desenvolvimento para Servidores II**, utilizando **HTML, CSS e JavaScript** no frontend, **Node.js com Express** no backend e **MySQL** para a persistência dos dados.

O sistema permite cadastrar, consultar, atualizar e excluir alunos (CRUD) por meio de uma API REST.

**Versão atual:** 2.0 — integração com MySQL e arquitetura Service e Repository.

## Identificação

**Aluno:** Artur Barbosa da Silva  
**RA:** 2650832413021  
**Curso:** Sistemas para Internet  
**Turma:** 5º semestre  
**Observação:** atualmente cursando o 6º semestre.

## Funcionalidades

### Frontend

- formulário de cadastro com os campos RA, nome, e-mail, curso e turma;
- botões **Cadastrar aluno**, **Editar**, **Excluir**, **Atualizar aluno** e **Cancelar edição**;
- confirmação antes da exclusão;
- mensagens de sucesso e erro;
- tabela com os alunos cadastrados e total de registros;
- representação dos dados em JSON;
- comunicação com o backend utilizando `fetch()`.

### Backend

- API REST com Node.js e Express;
- CRUD completo de alunos;
- persistência no MySQL utilizando pool de conexões e consultas preparadas (`mysql2`);
- variáveis de ambiente com `dotenv`;
- validação de campos obrigatórios, e-mail e RA duplicado;
- tratamento de JSON inválido, registro inexistente e rota inexistente.

## Tecnologias utilizadas

### Frontend

- HTML
- CSS
- JavaScript
- Fetch API
- Live Server

### Backend

- Node.js
- Express
- CORS
- MySQL
- mysql2
- dotenv

## Arquitetura do backend

```text
Requisição HTTP
  → Router      (identifica o método e o endpoint)
  → Controller  (recebe a requisição e produz a resposta HTTP)
  → Service     (coordena as regras da operação)
  → Model       (normaliza e valida os dados)
  → Repository  (executa os comandos SQL)
  → MySQL       (armazena os dados de forma persistente)
```

## Configuração do MySQL

1. Instale e inicie o **MySQL Server** (porta padrão `3306`).
2. Abra o **MySQL Workbench** (ou outro cliente MySQL) e conecte-se ao servidor local.
3. Execute o script:

```text
database/schema.sql
```

O script cria o banco `sistema_academico` e a tabela `alunos` com as colunas `id`, `ra`, `nome`, `email`, `curso`, `turma`, `ativo`, `criado_em` e `atualizado_em`.

Também é possível executá-lo pelo terminal:

```bash
mysql -u root -p < database/schema.sql
```

## Variáveis de ambiente

Dentro da pasta `backend`, copie o arquivo de exemplo:

```bash
cp .env.example .env
```

Preencha o arquivo `backend/.env` com os dados do seu MySQL:

```text
PORT=3000
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=
DB_NAME=sistema_academico
DB_CONNECTION_LIMIT=10
```

| Variável | Descrição |
| --- | --- |
| `PORT` | Porta do servidor Express |
| `DB_HOST` | Endereço do servidor MySQL |
| `DB_PORT` | Porta do MySQL |
| `DB_USER` | Usuário do MySQL |
| `DB_PASSWORD` | Senha do usuário do MySQL |
| `DB_NAME` | Nome do banco de dados |
| `DB_CONNECTION_LIMIT` | Quantidade máxima de conexões no pool |

Se a senha contiver `#`, envolva o valor em aspas simples (por exemplo, `DB_PASSWORD='minha#senha'`). Sem aspas, o `dotenv` interpreta o restante como comentário.

No MySQL 8.4, que autentica com `caching_sha2_password`, a conexão em `localhost`/`127.0.0.1` obtém a chave pública do servidor automaticamente (`allowPublicKeyRetrieval` em `backend/src/config/database.js`).

O arquivo `backend/.env` contém credenciais e **não é enviado ao GitHub** (está no `.gitignore`).

## Como executar o projeto

### Backend

Com o MySQL em execução e o `.env` configurado:

```bash
cd backend
npm install
npm run dev
```

Saída esperada:

```text
Conexão com o MySQL realizada com sucesso.
Servidor disponível em http://localhost:3000
```

Se o MySQL estiver indisponível ou as credenciais estiverem incorretas, o servidor exibe `Não foi possível conectar ao MySQL` e é encerrado.

### Frontend

Abra o arquivo `frontend/index.html` com a extensão **Live Server** do Visual Studio Code.

O frontend se comunica com a API em:

```text
http://localhost:3000/api/alunos
```

## Endpoints disponíveis

| Método | Endpoint | Finalidade | Status de sucesso |
| --- | --- | --- | --- |
| `GET` | `/api/health` | Verificar o servidor | `200 OK` |
| `GET` | `/api/alunos` | Listar os alunos | `200 OK` |
| `GET` | `/api/alunos/:id` | Consultar um aluno | `200 OK` |
| `POST` | `/api/alunos` | Cadastrar um aluno | `201 Created` |
| `PUT` | `/api/alunos/:id` | Atualizar um aluno | `200 OK` |
| `DELETE` | `/api/alunos/:id` | Excluir um aluno | `200 OK` |

Exemplo de corpo para `POST` e `PUT`:

```json
{
  "ra": "2026001",
  "nome": "Marcos Costa",
  "email": "marcos.costa@email.com",
  "curso": "SI",
  "turma": "2º semestre"
}
```

Respostas de erro:

| Situação | Status |
| --- | --- |
| Campo obrigatório vazio ou e-mail inválido | `400 Bad Request` |
| ID inválido (ex.: `/api/alunos/abc`) | `400 Bad Request` |
| JSON inválido no corpo da requisição | `400 Bad Request` |
| Aluno inexistente | `404 Not Found` |
| Rota inexistente | `404 Not Found` |
| RA já cadastrado | `409 Conflict` |
| Falha interna (ex.: banco indisponível) | `500 Internal Server Error` |

## Coleção do Insomnia

A coleção está em `docs/insomnia/` e contém as requisições: Verificar servidor, Listar alunos, Buscar aluno por ID, Cadastrar aluno, Atualizar aluno, Excluir aluno, Cadastrar RA duplicado e Buscar aluno inexistente.

Arquivo exportado pelo Insomnia (formato YAML): `docs/insomnia/sistema-academico-ds2-p3.yaml`.

Para importar: **Insomnia → Import → File** e selecione o arquivo. As requisições usam `http://localhost:3000`. Nas requisições com `:id` (buscar, atualizar e excluir), ajuste o ID para um aluno existente no seu banco.

## Evidências

### P3 — versão 2.0

Pasta `docs/evidencias/`:

| Arquivo | Conteúdo |
| --- | --- |
| `01-frontend.png` | Formulário, tabela com aluno e botões Editar/Excluir |
| `02-edicao.png` | Formulário em edição com Atualizar aluno e Cancelar edição |
| `03-servidor-mysql.png` | Terminal com a conexão ao MySQL e o servidor disponível |
| `04-cadastro-insomnia.png` | `POST /api/alunos` com `201 Created` |
| `05-atualizacao-insomnia.png` | `PUT /api/alunos/:id` com `200 OK` |
| `06-exclusao-insomnia.png` | `DELETE /api/alunos/:id` com `200 OK` |
| `07-banco-dados.png` | `SELECT * FROM alunos;` no MySQL |
| `08-persistencia.png` | `GET /api/alunos` após reiniciar o backend |

### P2 — versão 1.2

As evidências da P2 foram preservadas em `docs/evidencias/p2/`:

```text
01-frontend.png
02-backend-terminal.png
03-insomnia-post.png
04-insomnia-get.png
```

## Estrutura principal

```text
sistema-academico-ds2/
├── backend/
│   ├── src/
│   │   ├── config/
│   │   │   └── database.js
│   │   ├── controller/
│   │   ├── model/
│   │   ├── repository/
│   │   ├── routes/
│   │   ├── service/
│   │   ├── app.js
│   │   └── server.js
│   ├── .env.example
│   ├── package.json
│   └── package-lock.json
├── database/
│   └── schema.sql
├── docs/
│   ├── evidencias/
│   │   └── p2/
│   └── insomnia/
├── frontend/
│   ├── css/
│   ├── js/
│   │   ├── controller/
│   │   ├── model/
│   │   ├── service/
│   │   └── view/
│   └── index.html
├── .gitignore
└── README.md
```

## Projeto acadêmico

Projeto desenvolvido como atividade da disciplina **Desenvolvimento para Servidores II** do curso de **Sistemas para Internet**.