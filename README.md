# Curso Alura Agente RAG

Workspace com dois projetos integrados para demonstrar uma solucao de atendimento com IA, RAG e interface web profissional.

O sistema combina uma API Python com FastAPI, responsavel pelo agente e pela recuperacao de conhecimento, com um frontend em Next.js que oferece a experiencia de chat e consulta de documentos.

## Projetos

| Projeto | Caminho | Responsabilidade |
|---|---|---|
| Backend | `backend/` | API de IA com FastAPI, Clean Architecture, LLM, embeddings e RAG sobre uma base local de conhecimento. |
| Frontend | `frontend/` | Interface web em Next.js para chat, exibicao de fontes e chamadas proxy para a API. |

## Visao Geral

Este workspace representa uma aplicacao full stack de assistente inteligente para atendimento e operacoes logisticas. A API recebe perguntas, busca evidencias em documentos locais e retorna respostas com fontes rastreaveis. O frontend consome essa API por rotas internas do Next.js, evitando problemas de CORS e mantendo a integracao simples para uso local.

Principais capacidades:

- Chat com assistente de IA especializado em logistica.
- RAG com documentos `.txt` e `.pdf`.
- Retorno de fontes com categoria, score, paginas e indice de chunk.
- Configuracao basica de seguranca com CORS controlado, headers HTTP e rate limit.
- Comunicacao protegida entre frontend e backend com JWT Bearer.
- Backend organizado com separacao entre dominio, aplicacao, infraestrutura e apresentacao.
- Frontend responsivo com abas para assistente e documentos.
- Testes unitarios e de integracao no backend.
- Estrutura adequada para evoluir para banco vetorial persistente, autenticacao e pipelines de deploy.

## Arquitetura

```text
.
|-- backend/
|   |-- app/
|   |   |-- agents/
|   |   |-- application/
|   |   |-- core/
|   |   |-- domain/
|   |   |-- infrastructure/
|   |   |-- presentation/
|   |   `-- rag/
|   |-- data/knowledge/
|   |-- tests/
|   |-- pyproject.toml
|   `-- README.md
|-- frontend/
|   |-- src/
|   |   |-- app/
|   |   |-- components/
|   |   `-- lib/
|   |-- package.json
|   `-- README.md
`-- README.md
```

Fluxo principal:

1. O usuario envia uma pergunta no frontend.
2. O Next.js encaminha a requisicao para a API Python.
3. O backend transforma a pergunta em embedding.
4. O RAG busca trechos relevantes na base `backend/data/knowledge`.
5. O LLM recebe contexto e pergunta.
6. A API retorna resposta e fontes.
7. O frontend exibe a resposta de forma rastreavel.

## Stack

| Camada | Tecnologias |
|---|---|
| Backend | Python 3.12+, FastAPI, Uvicorn, Pydantic Settings, LangChain OpenAI, OpenAI Embeddings, pypdf, Pytest, Ruff |
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS, ESLint, lucide-react |
| IA/RAG | OpenAI, embeddings, chunking, busca vetorial em memoria e recuperacao com score minimo |

## Requisitos

- Python 3.12 ou superior.
- Node.js 20 ou superior.
- npm 10 ou superior.
- Chave `OPENAI_API_KEY` para execucao real com OpenAI.

## Configuracao

### Backend

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e ".[dev]"
pip install langchain-openai langchain-core pypdf
Copy-Item .env.example .env
```

Edite `backend/.env`:

```env
APP_NAME=API IA Agent RAG
APP_VERSION=0.1.0
ENVIRONMENT=development
DEBUG=false
CORS_ALLOWED_ORIGINS=http://127.0.0.1:3000,http://localhost:3000
RATE_LIMIT_ENABLED=true
RATE_LIMIT_REQUESTS=60
RATE_LIMIT_WINDOW_SECONDS=60
SECURITY_HEADERS_ENABLED=true
JWT_AUTH_ENABLED=true
JWT_SECRET_KEY=dev-secret-change-me
JWT_ISSUER=rag-frontend
JWT_AUDIENCE=rag-backend
JWT_ALGORITHM=HS256
LLM_PROVIDER=openai
LLM_MODEL=gpt-4.1-mini
LLM_TEMPERATURE=0.0
EMBEDDING_PROVIDER=openai
EMBEDDING_MODEL=text-embedding-3-small
KNOWLEDGE_BASE_PATH=data/knowledge
RAG_CHUNK_SIZE=1000
RAG_CHUNK_OVERLAP=200
RAG_SEARCH_LIMIT=4
OPENAI_API_KEY=sua_chave_openai
```

### Frontend

```powershell
cd frontend
npm install
Copy-Item .env.example .env.local
```

Edite `frontend/.env.local`:

```env
API_BASE_URL=http://127.0.0.1:8000
API_JWT_SECRET_KEY=dev-secret-change-me
API_JWT_ISSUER=rag-frontend
API_JWT_AUDIENCE=rag-backend
API_JWT_EXPIRES_SECONDS=300
```

## Como Executar

Terminal 1, API:

```powershell
cd backend
.\.venv\Scripts\Activate.ps1
uvicorn app.main:app --reload
```

API local:

```text
http://127.0.0.1:8000
```

Documentacao da API:

```text
http://127.0.0.1:8000/docs
```

Terminal 2, frontend:

```powershell
cd frontend
npm run dev
```

Aplicacao web:

```text
http://127.0.0.1:3000
```

## Endpoints Principais

| Metodo | Endpoint | Origem | Descricao |
|---|---|---|---|
| GET | `/health` | Backend | Verifica disponibilidade da API. |
| POST | `/api/v1/chat` | Backend | Envia pergunta ao assistente e recebe resposta com fontes RAG. |
| GET | `/api/health` | Frontend | Proxy Next.js para `/health`. |
| POST | `/api/chat` | Frontend | Proxy Next.js para `/api/v1/chat`. |
| POST | `/api/rag/pdf-test` | Frontend | Proxy planejado para `/api/v1/rag/pdf/test`. O backend atual precisa expor essa rota para o fluxo funcionar. |

## Seguranca Basica

O backend aplica uma configuracao inicial de seguranca em `backend/app/core/security.py`:

- CORS restrito aos dominios definidos em `CORS_ALLOWED_ORIGINS`.
- Headers `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy` e `Permissions-Policy`.
- Rate limit em memoria configuravel por `RATE_LIMIT_REQUESTS` e `RATE_LIMIT_WINDOW_SECONDS`.
- JWT HS256 no endpoint `/api/v1/chat`, enviado pelo proxy do frontend via header `Authorization`.

O frontend tambem aplica headers equivalentes via `frontend/next.config.ts`.

Use um valor forte e privado para `JWT_SECRET_KEY` no backend e o mesmo valor em `API_JWT_SECRET_KEY` no frontend. O valor `dev-secret-change-me` serve apenas para desenvolvimento local.

Esta configuracao e adequada para desenvolvimento e primeira camada de protecao. Em producao, o rate limit deve preferencialmente ficar em uma camada persistente ou compartilhada, como gateway, proxy reverso, Redis ou WAF.

## Modo MCP

Este workspace pode ser trabalhado em modo MCP/Codex como dois contextos de projeto:

| Contexto MCP | Raiz recomendada | Uso |
|---|---|---|
| `backend` | `backend/` | Ler, testar e evoluir a API, os casos de uso, os adapters de RAG e a base de conhecimento. |
| `frontend` | `frontend/` | Ajustar interface, componentes, rotas proxy e integracao visual com a API. |

Modelo de operacao recomendado para agentes:

- Tratar `backend/README.md` como fonte detalhada da API.
- Tratar `frontend/README.md` como fonte detalhada da interface.
- Usar este README raiz como mapa do workspace.
- Validar mudancas de backend com `pytest` e `ruff check .`.
- Validar mudancas de frontend com `npm run lint` e `npm run build`.
- Conferir contratos entre `frontend/src/lib/types.ts`, rotas proxy do Next.js e schemas FastAPI antes de alterar payloads.

Observacao: o codigo atual nao implementa um servidor MCP proprio. A secao acima descreve o modo de trabalho do workspace com ferramentas compativeis com MCP/Codex, mantendo os projetos separados e rastreaveis.

## Testes e Qualidade

Backend:

```powershell
cd backend
pytest
ruff check .
```

Frontend:

```powershell
cd frontend
npm run lint
npm run build
```

## Documentacao Detalhada

- [Documentacao do projeto e fluxogramas](docs/PROJETO.md)
- [README do backend](backend/README.md)
- [README do frontend](frontend/README.md)

## Pontos de Evolucao

- Persistir embeddings em um banco vetorial.
- Criar endpoint administrativo para reindexacao da base.
- Implementar autenticacao e controle de acesso.
- Alinhar ou remover o proxy `/api/rag/pdf-test` caso o backend nao exponha o endpoint correspondente.
- Adicionar pipeline de CI para testes e build dos dois projetos.

## Licenca

MIT.

Autor: Ronaldo Aguiar.
