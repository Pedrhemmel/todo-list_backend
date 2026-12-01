Todo List API — Manual de Construção (Dias 2 a 14)

Curso Desenvolvedor Full Stack — SENAC Minas Gerais · UC 2 — Construir aplicações back-end

Backend do ToDo List construído em 14 dias, arquivo por arquivo. Versão resumida dos manuais dos Dias 2 a 14.

O manual do Dia 1 ("Consultar se a API está no ar") não foi enviado. Pelos outros manuais: a API ficou no ar com GET / e 2 testes passando.

Sumário
Arquitetura
Instalação e configuração
Autenticação
Endpoints
Contrato JSON
Regras de negócio
Erros
Analytics
CORS e front-end
Dia a dia
Checklist de entrega
1. Arquitetura

Camadas, com a regra: serviço não sabe SQL, rota não sabe banco.

POST /usuarios ─► rota ─► serviço ─► Usuario ─► repositório ─► banco
                  HTTP    regra      hash       gravação       SQLite/Render
Pasta	Papel
app/core/	Configuração, segurança, exceções e datas
app/db/	Conexão, sessão e Base do ORM
app/models/	Entidades (Usuario, Tarefa) e enums, com as regras que são delas
app/repositories/	Única camada que conversa com o banco
app/services/	Orquestra as operações; não conhece HTTP (não importa fastapi)
app/schemas/	Contrato Pydantic de entrada e saída
app/api/	Rotas (routers/) e dependências
app/main.py	Cria o app, registra rotas e traduz erros em HTTP

Decisão central (Dia 14): as entidades não são modelos anêmicos. normalizar_email, senha_confere, concluir, reabrir e esta_atrasada moram nelas.

2. Instalação e configuração

Venv ativo e comandos sempre na raiz do projeto.

Biblioteca	Versão	Uso	Dia
uvicorn[standard]	0.52.4	Servidor	1
sqlalchemy	2.0.52	ORM	2
psycopg[binary]	3.3.6	Driver PostgreSQL	2
pydantic[email]	2.13.5	Validação	2
python-dotenv	1.2.3	Lê o .env	2
bcrypt	5.0.0	Hash de senha	2
PyJWT	2.15.1	Tokens (importado como jwt)	4
pandas	3.0.6	Analytics (traz o numpy)	13
requests	—	Biblioteca nova do Dia 14 (versão não aparece)	14
pytest, httpx	—	Só desenvolvimento e testes	—
bash
pip install -r requirements.txt
copy .env.example .env        # Linux/macOS: cp
uvicorn app.main:app --reload # docs em http://localhost:8000/docs

O .env.example vai para o git (sem segredos); o .env nunca. O .gitignore ignora *.db.

Variável	Regra
DATABASE_URL	Obrigatória, sem valor padrão (senão o código levaria usuário e senha para o git)
JWT_SECRET	Obrigatória, mínimo 32 caracteres
JWT_EXPIRA_MINUTOS	Padrão 120
CORS_ORIGINS	Padrão http://localhost:5173,http://127.0.0.1:5173

Dois bancos (troca só comentando uma linha e descomentando a outra):

SQLite: DATABASE_URL=sqlite:///./todo_list.db
PostgreSQL no Render: postgresql+psycopg://USUARIO:SENHA@HOST.oregon-postgres.render.com/BANCO?sslmode=require (+psycopg no início e ?sslmode=require no fim).

Gerar o segredo: python -c "import secrets; print(secrets.token_hex(32))"

Comportamentos: sem DATABASE_URL ou com segredo curto, ConfiguracaoInvalida com mensagem explicando o conserto. O segredo é conferido na subida (segredo_jwt() no ciclo_de_vida): a API se recusa a subir em vez de quebrar no primeiro login. obter_configuracao() usa @lru_cache. Opções do engine: SQLite com check_same_thread=False e StaticPool; PostgreSQL com pool_pre_ping=True.

3. Autenticação
POST /usuarios (o cadastro não faz login).
POST /usuarios/login devolve accessToken.
Enviar Authorization: Bearer <token>. No /docs, usar o botão Authorize.
JWT HS256 com sub (id) e exp. É assinado, não criptografado: só vai o id e a validade.
ler() fixa o algoritmo (bloqueia alg: none) e exige sub e exp.
Token vencido: "Sessão expirada. Entre novamente."; outros problemas: "Sessão inválida. Entre novamente.".
O usuário do token precisa ainda existir.
HTTPBearer(auto_error=False): a falta de token vira NaoAutenticado e passa pelo tratador único.
usuario: UsuarioAtual na rota a protege. Todo 401 traz WWW-Authenticate: Bearer.
Login com a mesma mensagem para e-mail inexistente e senha errada ("E-mail ou senha incorretos."), para não revelar quais e-mails existem.
Senha só como hash bcrypt, limite de 72 bytes.
O dono da tarefa vem sempre do token.
4. Endpoints (11)
Método	Rota	Auth	Descrição
GET	/	Não	API no ar
POST	/usuarios	Não	Cadastrar (201, 409, 422)
POST	/usuarios/login	Não	Entrar (200, 401)
GET	/usuarios/me	Sim	Usuário logado
POST	/tasks	Sim	Criar tarefa (nasce pendente)
GET	/tasks	Sim	Listar, com filtros, ordenação e paginação
GET	/tasks/resumo	Sim	Números do Painel
GET	/tasks/analytics	Sim	Análises (pandas)
GET	/tasks/{tarefa_id}	Sim	Consultar
PATCH	/tasks/{tarefa_id}	Sim	Atualizar parcialmente
DELETE	/tasks/{tarefa_id}	Sim	Remover (204)

Rotas fixas (/resumo, /analytics) devem vir antes de /{tarefa_id}, senão resumo é lido como id inválido (422).

GET /tasks
URL	Regra	Padrão
status	pendente ou concluida	—
prioridade	baixa, media, alta, urgente	—
prazoAte	AAAA-MM-DD; só tarefas com prazo até a data	—
busca	máx. 200; contido no título, sem diferenciar maiúsculas	—
ordenarPor	criadoEm, prazo, prioridade	criadoEm
ordem	asc, desc	desc
limit	1 a 1000	100
offset	>= 0	0
Filtros se combinam (AND). Sem resultado: lista vazia, não 404.
busca usa icontains(..., autoescape=True): % e _ são texto. Busca em branco é ignorada.
Prioridade ordena por peso (urgente, alta, media, baixa), não alfabeticamente.
Ordenando por prazo, as sem prazo vão para o fim nos dois sentidos. Desempate sempre por id.
X-Total-Count = total que atende ao filtro, contado antes do limit/offset. O corpo continua sendo uma lista.
PATCH /tasks/{id}

Todos os campos são opcionais ({} não muda nada). Só os enviados mudam: {"prazo": null} apaga o prazo; omitir o mantém (sentinela NAO_INFORMADO + model_dump(exclude_unset=True)). status aceita pendente ou concluida.

Erros de tarefa
Situação	Resposta
Tarefa de outra pessoa	403 "Esta tarefa pertence a outro usuário." (e ela não muda)
Inexistente	404 "Tarefa não encontrada."
GET /tasks/abc	422 "O campo 'tarefa_id' precisa ser um número inteiro."
Sem token	401

Analytics: dias de 1 a 90 (padrão 7).

5. Contrato JSON

Saída em camelCase (criadoEm, usuarioId, accessToken); Python em snake_case. Datas sempre em UTC (DataHoraUTC).

Schema	Campos
UsuarioCreate	nome (1–120), email, senha (6 a 72 bytes)
UsuarioLogin	email, senha
UsuarioOut	id, nome, email, criadoEm (nunca a senha)
SessaoOut	accessToken, tokenType ("bearer"), expiraEm, usuario
TarefaCreate	titulo (1–200), prioridade (padrão media), prazo. Sem usuarioId nem status (ignorados)
TarefaUpdate	titulo, status, prioridade, prazo, todos opcionais
TarefaOut	id, usuarioId, titulo, status, prioridade, prazo, criadoEm, atualizadoEm, concluidoEm
ResumoOut	total, pendentes, concluidas, atrasadas
AnalyticsOut	ver seção 8
6. Regras de negócio
Regra	Descrição
RN-01	E-mail único (normalizado com strip().lower()); conferido no serviço, com unique do banco como última defesa
RN-02	Toda tarefa nasce pendente (o construtor não tem parâmetro status)
RN-03	Controle da data de conclusão (abaixo)
RN-04	O dono existe, garantido pela autenticação
RN-05	Senha guardada como hash

RN-03:

Transição	concluidoEm
pendente → concluída	momento atual (UTC)
concluída → pendente	null
concluída → concluída	não muda (impede falsificar a data)

status e concluido_em são somente leitura (tarefa.status = ... dá AttributeError). Só concluir, reabrir e definir_status os alteram, sempre juntos. O serviço apenas encaminha; a regra fica num lugar só.

Atrasada (esta_atrasada): sem prazo ou concluída nunca atrasa; prazo < hoje (vencer hoje ainda não é atraso).

Enums: StatusTarefa (pendente, concluida); PrioridadeTarefa (baixa, media, alta, urgente; pesos urgente 0, alta 1, media 2, baixa 3); CampoOrdenacao (criadoEm, prazo, prioridade); Ordem (asc, desc).

Validações da Tarefa: título vazio → TituloObrigatorio (título sem espaços nas pontas); prioridade inválida → ValorInvalido com os valores aceitos; atualizado_em atualiza sozinho; apagar o usuário apaga as tarefas (cascade="all, delete-orphan").

7. Tradução de erros

O domínio nunca lança HTTPException. Um único tratador no main.py consulta STATUS_POR_ERRO (vale o primeiro tipo que casar, do específico ao geral).

Família	HTTP
RecursoNaoEncontrado (UsuarioNaoEncontrado, TarefaNaoEncontrada)	404
EmailJaCadastrado ("Já existe uma conta com este e-mail.")	409
NaoAutenticado (CredenciaisInvalidas, TokenInvalido)	401
AcessoNaoAutorizado	403
RegraDeNegocioViolada (TituloObrigatorio, ValorInvalido)	422
ErroDeDominio (rede de segurança)	400

Erros de validação do Pydantic também saem em português, em 422, com detail em texto e lista erros (campo + mensagem). Ex.: "O campo 'email' é obrigatório.", "E-mail inválido.", "Data inválida em 'X'. Use o formato AAAA-MM-DD.".

Requisição	Dia 2	Dia 3
E-mail repetido	500	409
Corpo sem email	422 em inglês	422 em português
Senha "123"	422 em inglês	422 em português
Nome só com espaços	500	422
8. Analytics

app/services/analytics.py é o único arquivo com pandas. A lista de tarefas vira um DataFrame (colunas status, prioridade, prazo, criado_em, concluido_em, dia_conclusao) e as perguntas são respondidas na tabela inteira, sem for.

Campo	Pergunta	Como
total, concluidas	Contagens	len e filtro booleano
taxaConclusao	% concluído	arredondar(concluidas / total * 100); 0 sem tarefas
concluidasPorDia, concluidasNaJanela	Concluídas por dia dos últimos dias	value_counts() + reindex(janela, fill_value=0)
pendentesPorPrioridade	Pendentes por prioridade	value_counts() + reindex; sempre as 4
tempoMedioConclusaoDias	Dias médios criação → conclusão	subtração de datas, .mean(), round(..., 1); null se nada concluído
concluidasPorDiaDaSemana	Dias da semana com mais conclusões	.dt.dayofweek; chaves seg a dom; histórico inteiro
percentualNoPrazo	% das concluídas com prazo feitas no prazo	média de True/False × 100; null se não há concluída com prazo
Armadilha: sem o reindex, dias sem conclusão somem e o gráfico fica com buracos.
arredondar = math.floor(valor + 0.5): 12,5 → 13 como o Math.round do JavaScript (o round() do Python daria 12).
"No prazo" inclui o próprio dia (<=).
O fuso do servidor decide em que dia a tarefa foi concluída.
Os 4 primeiros campos têm os nomes da AnalyticsPage do front.
9. CORS e front-end
Front em localhost:5173, API em localhost:8000: sem CORS o navegador bloqueia. Curl, Python e o /docs não são afetados.
CORSMiddleware: allow_origins do CORS_ORIGINS, allow_credentials=False (token vai no cabeçalho), métodos e cabeçalhos * e expose_headers=["X-Total-Count"] (sem isso o JavaScript não lê o total).
localhost e 127.0.0.1 são origens diferentes. Em produção entra o endereço real do front no .env.
Preflight de http://localhost:5173 → 200; de http://site-estranho.com → 400.
O README de entrega traz a tabela função do front → endpoint, ponto de partida para ligar o front React.
10. Construção dia a dia

Ordem de sempre, de baixo para cima: exceção/modelo → repositório → serviço → schema → rota → main.py.

Dia 2 — Criar uma conta (0.2.0)

Nasce o banco e o POST /usuarios. Cria core/ (config.py, datas.py com agora_utc, security.py com HashDeSenha/HashBcrypt, exceptions.py), db/database.py, models/usuario.py, repositories/ (base.py, usuario.py), services/usuario.py, schemas/ (base.py, usuario.py), api/dependencies.py, routers/usuarios.py, e o ciclo_de_vida no main.py. A classe abstrata HashDeSenha permite trocar o bcrypt por um HashFake nos testes. Commit: Feat Cadastra usuários no banco com senha em hash

Dia 3 — E-mail único e erros em português (0.3.0)

Hierarquia de exceções por família, email_existe no repositório, checagem no serviço, STATUS_POR_ERRO e tradutor de validação no main.py. Commit: Feat Recusa e-mail repetido e responde erros em português

Dia 4 — Login (0.4.0)

PyJWT, JWT_SECRET, TokenJWT (emitir/ler), autenticar/entrar, Sessao, UsuarioLogin/SessaoOut, POST /usuarios/login, 401 na tabela de erros. 12 arquivos alterados. Commit: Feat Implementa o login com token JWT

Dia 5 — Perfil pelo token (0.5.0)

usuario_do_token, obter_usuario_atual/UsuarioAtual, GET /usuarios/me, cabeçalho WWW-Authenticate: Bearer. O /docs ganha o Authorize. Commit: Feat Identifica o usuário pelo token e expõe o perfil

Dia 6 — Criar uma tarefa (0.6.0)

TituloObrigatorio, enums.py, entidade Tarefa (RN-02, relacionamento com Usuario, if TYPE_CHECKING: contra importação circular), TarefaRepositorio, TarefaServico.criar, TarefaCreate/TarefaOut, routers/tasks.py com POST /tasks. A tabela já nasce com concluido_em (usada só no Dia 9). Commit: Feat Cria tarefas para o usuário logado

Dia 7 — Listar (0.7.0)

listar(usuario_id) com WHERE usuario_id e ORDER BY criado_em DESC, id DESC; GET /tasks com X-Total-Count; lista vazia em vez de 404. Commit: Feat Lista as tarefas do usuário logado

Dia 8 — Consultar, editar, excluir (0.8.0)

TarefaNaoEncontrada (404) e AcessoNaoAutorizado (403); sentinela NAO_INFORMADO e AlteracoesDaTarefa; buscar/atualizar/remover no serviço (a checagem de dono mora só no buscar); TarefaUpdate; GET/PATCH/DELETE /tasks/{id}. Commit: Feat Consulta, edita e exclui tarefas com checagem de dono

Dia 9 — Concluir e reabrir (0.9.0)

status vira hybrid_property (funciona também no SQL); concluir, reabrir, definir_status (RN-03); Usuario.tarefas_pendentes(); status no TarefaUpdate e no atualizar. A linha if self.status is StatusTarefa.CONCLUIDA: return é a mais importante do dia.

Passo	status	concluidoEm
PATCH concluida	concluida	agora (UTC)
PATCH só o título	concluida	mesma data
PATCH concluida de novo	concluida	mesma data
PATCH pendente	pendente	null
PATCH concluida outra vez	concluida	data nova
PATCH arquivada	—	422

Commit: Feat Conclui e reabre tarefas com a data controlada pela entidade

Dia 10 — Filtrar e buscar (0.10.0)

FiltroDeTarefas (dataclass frozen) carrega os critérios da rota ao repositório, onde cada um vira uma condição a mais no WHERE. listar(filtro) não muda de assinatura quando o filtro cresce. Verificação com 4 tarefas: sem filtro 4; status=pendente 3; prioridade=alta 2; pendente + alta 1; busca=PLANILHA 2; busca=% 1; prazoAte em 7 dias 2; busca só com espaços 4. Commit: Feat Filtra tarefas por status, prioridade, prazo e texto

Dia 11 — Ordenar, paginar e CORS (0.11.0)

CampoOrdenacao/Ordem, PaginaDeTarefas (tarefas + total), case por pesos de prioridade, limit/offset, CORSMiddleware, origens_permitidas na configuração. Armadilhas: (1) contar o total depois do limit faz o total nunca passar da página; (2) sem expose_headers, o JavaScript não lê X-Total-Count. Verificação com 5 tarefas: limit=2 com offset 0, 2 e 4 traz 2, 2 e 1 tarefas, sem repetição, X-Total-Count: 5. Commit: Feat Ordena e pagina a listagem, com CORS para o front-end

Dia 12 — Painel (0.12.0)

esta_atrasada na entidade, todas_do_usuario (sem filtro nem limite de 100), Resumo (dataclass) e TarefaServico.resumo, ResumoOut, GET /tasks/resumo antes de /{tarefa_id}. O serviço pergunta à tarefa se está atrasada e conta as respostas.

Situação	Resposta
sem token	401
5 tarefas do Dia 11	total 5, pendentes 4, concluidas 1
+ tarefa com prazo ontem	total 6, pendentes 5, atrasadas + 1
segundo usuário, sem tarefas	tudo 0
rota depois de /{tarefa_id}	422

Commit: Feat Calcula os números do Painel

Dia 13 — Analytics com pandas (0.13.0)

pandas==3.0.6; novos services/analytics.py e schemas/analytics.py; arredondar, _montar_tabela, _concluidas_por_dia, _pendentes_por_prioridade, calcular; obter_analytics_servico; GET /tasks/analytics. Verificação: 3 de 6 concluídas → taxaConclusao: 50; pendentesPorPrioridade urgente 1, alta 0, media 1, baixa 1; dias=3 ok, dias=91 → 422. Commit: Feat Calcula as análises da página Analytics com pandas

Dia 14 — Insights e entrega (1.0.0)

Três análises novas (tempo médio, dia da semana, % no prazo), campos novos no AnalyticsOut (documentando quando vêm null), docstring final de models/__init__.py e o README de entrega. Estrutura exigida do README: projeto e arquitetura, instalação, dois bancos, autenticação, endpoints, contrato JSON, Analytics, integração com o front, limitações conhecidas, tabela dos 14 dias. O PDF menciona script cliente e configuração final, mas só detalha o README e o checklist. Commit: Feat Acrescenta insights de produtividade e entrega o projeto (depois git log --oneline e git push)

11. Checklist de entrega
Item	Como conferir
/docs lista os 11 endpoints	3 de usuários, 7 de tarefas e o GET /
import pandas só em analytics.py	Busca no VS Code (Ctrl+Shift+F)
Nenhum import fastapi em models/, services/, repositories/	Mesma busca
Sem token, /tasks responde 401	/docs sem Authorize
Token de outro usuário → 403	Segundo usuário consultando tarefa do primeiro
tarefa.status = ... levanta AttributeError	Verificação do Dia 9
Editar o título de tarefa concluída preserva concluidoEm	Verificação do Dia 9
Nenhuma resposta traz senha ou senhaHash	Cadastro, login e /usuarios/me
Erros 422 com detail em português	Qualquer campo inválido
Nenhum .env no git, um commit por dia	git log --oneline (este é o 14º)

Convenções: antes de todo commit, git add -A + git status e conferir que .env e todo_list.db não aparecem. Cada pacote reexporta o que oferece via __init__.py e __all__. Cada dia tem Ponto de verificação (uvicorn app.main:app --reload) e tabela de conferência.

Próximo passo, fora dos 14 dias: ligar o front-end React a esta API.copy README-resumido.md README.md      # Linux/macOS: cp README-resumido.md README.md