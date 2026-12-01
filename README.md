# Todo List API

Backend do ToDo List — curso Desenvolvedor Full Stack, SENAC Minas Gerais (UC 2 — Construir aplicações back-end).
Autor: Pedro Hemel.

## O que é o projeto

Uma API REST em FastAPI para cadastro de usuários, login com token JWT e gestão de tarefas (criar, listar, filtrar, ordenar, paginar, editar, concluir, excluir), com os números do Painel e as análises da página Analytics.

### Arquitetura em camadas

```
rota (api/) ─► serviço (services/) ─► repositório (repositories/) ─► banco
                      │
                      └─► entidade (models/): as regras moram aqui
```

- **api/** traduz HTTP em chamada de serviço. Sem regra de negócio.
- **services/** orquestra as operações e levanta exceções de domínio. Não conhece HTTP.
- **repositories/** é a única camada que conversa com o banco.
- **models/** são as entidades, com dados e regras (ex.: `concluir`, `reabrir`, `esta_atrasada`).
- **schemas/** é o contrato JSON (camelCase na API, snake_case no Python).
- **core/** reúne configuração, segurança, exceções e datas.
- `main.py` traduz as exceções de domínio em códigos HTTP.
- `pandas` aparece somente em `app/services/analytics.py`.

## Pré-requisitos e instalação

- Python 3.11 ou mais novo, Git e Visual Studio Code.

```
python -m venv venv
venv\Scripts\Activate.ps1      # PowerShell
pip install -r requirements.txt
copy .env.example .env         # depois edite o .env
uvicorn app.main:app --reload
```

A API sobe em http://localhost:8000 e a documentação em http://localhost:8000/docs.

## Os dois caminhos de banco

Escolha UM no `.env`, deixando uma linha `DATABASE_URL` ativa e a outra comentada:

1. **SQLite** (local): `DATABASE_URL=sqlite:///./todo_list.db` — o arquivo é criado sozinho.
2. **PostgreSQL no Render**: cole a *External Database URL*, trocando o início `postgresql://` por `postgresql+psycopg://` e acrescentando `?sslmode=require` no fim.

Outras variáveis: `JWT_SECRET` (mínimo 32 caracteres; gere com `python -c "import secrets; print(secrets.token_hex(32))"`), `JWT_EXPIRA_MINUTOS` (padrão 120) e `CORS_ORIGINS` (endereços do front-end, separados por vírgula).

## Autenticação

1. Cadastre-se em `POST /usuarios` (ex.: nome `Pedro Hemel`).
2. Faça login em `POST /usuarios/login` e copie o `accessToken`.
3. Envie em toda requisição protegida: `Authorization: Bearer <accessToken>`. No `/docs`, use o botão **Authorize**.

Sem token, ou com token inválido/expirado, a resposta é `401` com o cabeçalho `WWW-Authenticate: Bearer`.

## Endpoints

| Método | Caminho | Descrição |
|---|---|---|
| GET | `/` | Verifica se a API está no ar |
| POST | `/usuarios` | Cadastra usuário (201; 409 se o e-mail já existe) |
| POST | `/usuarios/login` | Entra e recebe o token |
| GET | `/usuarios/me` | Dados do usuário logado |
| POST | `/tasks` | Cria tarefa (nasce pendente) |
| GET | `/tasks` | Lista com filtros, ordenação e paginação; total em `X-Total-Count` |
| GET | `/tasks/resumo` | Total, pendentes, concluídas e atrasadas |
| GET | `/tasks/analytics` | Análises com pandas (`?dias=1..90`, padrão 7) |
| GET | `/tasks/{tarefaId}` | Consulta uma tarefa |
| PATCH | `/tasks/{tarefaId}` | Atualiza campos enviados (inclui `status`) |
| DELETE | `/tasks/{tarefaId}` | Remove (204) |

Parâmetros de `GET /tasks`: `status`, `prioridade`, `prazoAte` (AAAA-MM-DD), `busca`, `ordenarPor` (`criadoEm`, `prazo`, `prioridade`), `ordem` (`asc`, `desc`), `limit` (padrão 100) e `offset`.

Erros: `404` não existe, `403` é de outro usuário, `409` e-mail repetido, `401` sem login, `422` dado inválido (mensagem em português em `detail`).

## Contrato JSON

Os nomes saem em camelCase (`criadoEm`, `concluidoEm`, `usuarioId`). A API aceita camelCase e snake_case na entrada.

Resumo: `{"total": 5, "pendentes": 4, "concluidas": 1, "atrasadas": 0}`

## Análises do Analytics

`GET /tasks/analytics` devolve sete métricas: `total`, `concluidas`, `taxaConclusao`, `concluidasNaJanela`, `concluidasPorDia`, `pendentesPorPrioridade`, `tempoMedioConclusaoDias`, `concluidasPorDiaDaSemana` e `percentualNoPrazo`. Os quatro primeiros campos repetem os da `AnalyticsPage` do front-end. `tempoMedioConclusaoDias` e `percentualNoPrazo` vêm `null` quando não há dados para calcular.

## Integração com o front-end

O front React consome esta API: o `accessToken` do login vai no cabeçalho `Authorization`, o total da lista vem em `X-Total-Count` e o Painel e a página Analytics leem `/tasks/resumo` e `/tasks/analytics`.

## Limitações conhecidas

- Sem migrações de banco: as tabelas são criadas por `criar_tabelas()` se não existirem.
- A exclusão de tarefa é definitiva.
- O PATCH altera título, prioridade, prazo e status; não há outros campos.

## Os 14 dias

| Dia | Entrega | Versão |
|---|---|---|
| 1 | A API no ar | 0.1.0 |
| 2 | Criar uma conta | 0.2.0 |
| 3 | E-mail único e erros em português | 0.3.0 |
| 4 | Login com token JWT | 0.4.0 |
| 5 | Ver o meu perfil, autenticado pelo token | 0.5.0 |
| 6 | Criar uma tarefa | 0.6.0 |
| 7 | Listar as minhas tarefas | 0.7.0 |
| 8 | Consultar, editar e excluir | 0.8.0 |
| 9 | Concluir e reabrir | 0.9.0 |
| 10 | Filtrar e buscar | 0.10.0 |
| 11 | Ordenar e paginar | 0.11.0 |
| 12 | Ver os números do Painel | 0.12.0 |
| 13 | Ver as análises com pandas | 0.13.0 |
| 14 | Insights de produtividade e entrega | 1.0.0 |
