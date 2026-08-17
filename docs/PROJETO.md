# Documentacao do Projeto

## Resumo Executivo

O projeto implementa uma solucao full stack de assistente inteligente com RAG para atendimento e operacoes logisticas. A entrega esta organizada como um repositorio agregador com dois submodulos:

| Camada | Repositorio | Responsabilidade |
|---|---|---|
| Frontend | `frontend/` | Interface web em Next.js para chat, consulta de documentos e chamadas proxy. |
| Backend | `backend/` | API FastAPI com agente de IA, RAG, seguranca basica e rastreabilidade de fontes. |

O objetivo tecnico nao e apenas consumir um LLM. A API recupera evidencias em documentos locais antes de responder, reduzindo o risco de respostas inventadas e permitindo que o usuario veja as fontes usadas.

## Fluxograma Geral

```mermaid
flowchart TD
    A[Usuario] --> B[Frontend Next.js]
    B --> C[Rota proxy Next.js]
    C --> D{Gera JWT server-side}
    D --> E[Backend FastAPI]
    E --> F{Token JWT valido?}
    F -- Nao --> G[401 Unauthorized]
    F -- Sim --> H[Use case do assistente]
    H --> I[Gerar embedding da pergunta]
    I --> J[Buscar chunks similares]
    J --> K{Encontrou evidencia relevante?}
    K -- Nao --> L[Resposta sem chamar LLM]
    K -- Sim --> M[Montar contexto com fontes]
    M --> N[LLM OpenAI]
    N --> O[Resposta final]
    O --> P[Retorno com answer e sources]
    P --> B
    B --> Q[Exibicao da resposta e rastreabilidade]
```

## Fluxo de Inicializacao do Backend

```mermaid
flowchart TD
    A[Start FastAPI] --> B[Carregar Settings]
    B --> C[Configurar CORS, headers e rate limit]
    C --> D[Inicializar lifespan]
    D --> E[Carregar embeddings OpenAI]
    E --> F[Varredura de data/knowledge]
    F --> G[Carregar TXT e PDF]
    G --> H[Dividir documentos em chunks]
    H --> I[Gerar embeddings dos chunks]
    I --> J[Salvar no vector store em memoria]
    J --> K[API pronta]
    E -. erro .-> L[Registrar erro e manter API online]
    L --> K
```

## Fluxo de Chat

```mermaid
sequenceDiagram
    participant U as Usuario
    participant FE as Frontend Next.js
    participant PX as API Route Proxy
    participant API as FastAPI
    participant RAG as RAG
    participant LLM as OpenAI

    U->>FE: Envia pergunta
    FE->>PX: POST /api/chat
    PX->>PX: Assina JWT HS256
    PX->>API: POST /api/v1/chat + Bearer token
    API->>API: Valida JWT
    API->>RAG: Busca conhecimento relevante
    RAG-->>API: Chunks + metadata + score
    alt sem evidencia relevante
        API-->>PX: Resposta segura sem chamar LLM
    else com evidencia
        API->>LLM: Prompt + contexto + pergunta
        LLM-->>API: Resposta gerada
        API-->>PX: answer + sources
    end
    PX-->>FE: JSON normalizado
    FE-->>U: Exibe resposta e fontes
```

## Arquitetura do Backend

O backend segue uma organizacao inspirada em Clean Architecture:

| Camada | Responsabilidade |
|---|---|
| `presentation` | Rotas HTTP, schemas e dependencias do FastAPI. |
| `application` | Casos de uso e contratos da aplicacao. |
| `domain` | Entidades e modelos centrais. |
| `infrastructure` | Adaptadores concretos para LLM, embeddings e armazenamento vetorial. |
| `rag` | Ingestao, loaders, chunking, busca e recuperacao de conhecimento. |
| `core` | Configuracao, ciclo de vida, JWT e seguranca HTTP. |

Decisao senior: o caso de uso depende de portas, nao diretamente de provedores externos. Isso permite trocar OpenAI, vector store ou estrategia de recuperacao com menor impacto no fluxo principal.

## Arquitetura do Frontend

O frontend usa Next.js com App Router. As chamadas ao backend passam por API Routes internas:

| Rota Next.js | Backend chamado |
|---|---|
| `/api/health` | `/health` |
| `/api/chat` | `/api/v1/chat` |
| `/api/rag/pdf-test` | `/api/v1/rag/pdf/test` |

Essa decisao evita expor detalhes de autenticacao ao navegador. O JWT e criado no servidor Next.js e enviado ao backend via `Authorization: Bearer`.

## Seguranca

Controles implementados:

- CORS restrito por variavel de ambiente.
- Headers HTTP basicos de protecao.
- Rate limit simples em memoria.
- JWT HS256 entre frontend server-side e backend.
- Normalizacao de erros no frontend.
- Startup do RAG resiliente para ambiente serverless.

Limites atuais:

- O rate limit em memoria nao e ideal para multiplas instancias.
- JWT usa segredo compartilhado; para producao, o segredo deve ser forte e rotacionavel.
- Nao ha autenticacao de usuario final.
- Nao ha persistencia de embeddings.

## Operacao Local

Backend:

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e ".[dev]"
uvicorn app.main:app --reload
```

Frontend:

```powershell
cd frontend
npm install
npm run dev
```

URLs locais:

| Servico | URL |
|---|---|
| Frontend | `http://127.0.0.1:3000` |
| Backend | `http://127.0.0.1:8000` |
| Swagger | `http://127.0.0.1:8000/docs` |

## Deploy

O projeto pode ser publicado como dois deploys independentes:

| Camada | Plataforma | Observacao |
|---|---|---|
| Frontend | Vercel | Next.js detectado automaticamente. |
| Backend | Vercel | FastAPI com `requirements.txt` e app em `app/main.py`. |

Variaveis criticas:

Backend:

```env
OPENAI_API_KEY=
LLM_MODEL=gpt-4.1-mini
JWT_SECRET_KEY=
JWT_ISSUER=rag-frontend
JWT_AUDIENCE=rag-backend
```

Frontend:

```env
API_BASE_URL=https://url-do-backend
API_JWT_SECRET_KEY=
API_JWT_ISSUER=rag-frontend
API_JWT_AUDIENCE=rag-backend
```

`JWT_SECRET_KEY` e `API_JWT_SECRET_KEY` devem ter o mesmo valor.

## Qualidade

Comandos esperados:

```powershell
cd backend
python -m pytest --basetemp=.pytest_tmp
python -m ruff check .
```

```powershell
cd frontend
npm run lint
npm run build
```

## Decisoes e Trade-offs

| Decisao | Beneficio | Trade-off |
|---|---|---|
| Vector store em memoria | Simples para estudo e demo | Reindexa no startup e nao escala horizontalmente. |
| JWT entre proxies | Evita expor segredo ao navegador | Nao substitui autenticacao de usuario final. |
| RAG no startup | API ja inicia com base pronta | Pode aumentar cold start em serverless. |
| Submodulos no agregador | Mantem historico independente dos projetos | Exige cuidado ao clonar com `--recurse-submodules`. |
| Clean Architecture | Baixo acoplamento e boa testabilidade | Mais arquivos e contratos para um projeto pequeno. |

## Evolucao Recomendada

1. Persistir embeddings em banco vetorial.
2. Criar endpoint administrativo para reindexacao.
3. Adicionar autenticacao de usuario final.
4. Mover rate limit para Redis, gateway ou WAF.
5. Criar pipeline CI com testes de backend e build de frontend.
6. Observabilidade: logs estruturados, correlation id e metricas de latencia.
7. Revisar o endpoint `/api/rag/pdf-test`, que existe no frontend como proxy mas precisa de rota correspondente no backend.

## Conclusao Tecnica

A solucao esta bem posicionada como entrega de estudo e demonstracao profissional: separa frontend e backend, aplica RAG com rastreabilidade, usa camadas claras e adiciona controles basicos de seguranca. Para producao real, os principais proximos passos sao persistencia vetorial, autenticacao de usuario, observabilidade e infraestrutura de rate limit fora da memoria do processo.
