---
name: init-project
description: >-
  Inicializa e faz o bootstrap completo de um novo projeto utilizando a arquitetura AI Agent Harness. Pergunta a stack tecnológica ao usuário e gera toda a árvore de governança (.ai/, .agents/, docs/, templates, AGENTS.md, SPEC.md) e as camadas de Clean Architecture (Domain, Application, Infrastructure, Presentation/Web + Tests). Use sempre que o usuário pedir para iniciar, criar ou configurar um novo projeto ou aplicar o padrão do Harness.
---

# Skill: Init Project (Bootstrap do AI Agent Harness)

Esta skill automatiza a criação da infraestrutura completa do **AI Agent Harness** em qualquer novo projeto, deixando o repositório 100% configurado com governança multiagente, templates, regras e estrutura de Clean Architecture.

---

## 1. Passo Obrigatório: Descoberta e Pergunta de Stack (`ask_question`)

Como o Harness é **agnóstico de stack por padrão**, antes de gerar os arquivos você **DEVE** usar a ferramenta `ask_question` para alinhar com o usuário (caso ele ainda não tenha especificado no prompt):

1. **Nome do Projeto e Objetivo Principal** (se ainda não informado).
2. **Stack Tecnológica Principal**:
   - Exemplos de opções para `ask_question`:
     - `.NET 8 / C# (ASP.NET Core + EF Core + xUnit)`
     - `Node.js / TypeScript (NestJS ou Express + Prisma + Vitest/Jest)`
     - `Python (FastAPI ou Django + SQLAlchemy + Pytest)`
     - `Go / Java / Outra stack`
3. **Banco de Dados e Integrações Principais** (ex: PostgreSQL, SQL Server, SQLite, Docker).

---

## 2. Estrutura de Diretórios a ser Criada

Assim que o usuário responder a stack, crie a seguinte árvore completa no diretório do projeto (se não houver workspace ativo, crie em `C:\Users\Victor Oliveira\.gemini\antigravity\scratch\<NomeDoProjeto>` e recomende abrir como workspace):

```text
<NomeDoProjeto>/
├── .agents/                        # Customizações locais do repositório (versionadas no Git)
│   ├── agents/                     # Definições operacionais dos 5 agentes customizadas para a stack
│   │   ├── maestro/agent.md
│   │   ├── analista/agent.md
│   │   ├── engenheiro/agent.md
│   │   ├── tester/agent.md
│   │   └── revisor/agent.md
│   ├── rules/                      # Regras especializadas da stack escolhida
│   │   ├── architecture-rules.md
│   │   ├── stack-conventions.md    # Convenções da linguagem escolhida (ex: dotnet-conventions.md, ts-conventions.md)
│   │   ├── security-rules.md
│   │   ├── testing-quality-rules.md
│   │   └── workflow-iteration-rules.md
│   └── skills/                     # Skills locais do projeto
│       ├── maestro-orchestration/SKILL.md
│       ├── execute-task/SKILL.md
│       ├── validate-task/SKILL.md
│       └── release-project/SKILL.md
│
├── .ai/                            # Mecanismo de controle do Harness
│   ├── HARNESS.md                  # Manual operacional detalhado com a stack escolhida
│   ├── workflow-state.md           # Estado persistente (iniciado na Fase 00 / Task T00.01)
│   ├── tasks.md                    # Catálogo mestre das Fases (00 a 09) e tarefas iniciais
│   ├── agent-contract.md           # Contratos de entrada, saída (Agent Report) e Change Request
│   └── execution-log.md            # Log cronológico de auditoria
│
├── docs/                           # Documentação central do projeto
│   ├── product/                    # Visão, requisitos, regras de negócio e dúvidas abertas
│   │   ├── requirements.md
│   │   ├── business-rules.md
│   │   ├── acceptance-criteria.md
│   │   └── open-questions.md
│   ├── architecture/               # Arquitetura, modelo de dados, integrações e segurança
│   │   └── overview.md
│   ├── decisions/                  # Architecture Decision Records (ADRs)
│   │   └── ADR-0001-stack-e-clean-architecture.md
│   ├── phases/                     # Relatórios de conclusão de fases
│   ├── templates/                  # Templates oficiais do Harness
│   │   ├── adr-template.md
│   │   ├── agent-report-template.md
│   │   ├── change-request-template.md
│   │   ├── phase-completion-template.md
│   │   └── task-template.md
│   └── agent-runs/                 # Evidências e relatórios de execução por task
│       └── phase-00/T00.01/
│
├── src/                            # Código-fonte estruturado em Clean Architecture
│   ├── Domain/                     # (ou <Projeto>.Domain) Entidades puras, contratos, regras
│   ├── Application/                # (ou <Projeto>.Application) Casos de uso, DTOs, validadores
│   ├── Infrastructure/             # (ou <Projeto>.Infrastructure) ORM, banco, serviços externos
│   └── Web/ (ou Presentation/API)  # Controllers, Views/Endpoints, Startup/DI
│
├── tests/                          # Suites de testes automatizados
│   ├── UnitTests/
│   ├── IntegrationTests/
│   └── ArchitectureTests/
│
├── AGENTS.md                       # Regras globais permanentes do repositório
├── SPEC.md                         # Especificação inicial do projeto
└── README.md                       # Documentação de apresentação com links para o Harness
```

---

## 3. Conteúdo Obrigatório dos Arquivos Base do `.ai/` e `docs/templates/`

### 3.1 `.ai/HARNESS.md`
Preencha com o nome do projeto, a stack escolhida, os 5 agentes, a máquina de estados (`BACKLOG`, `READY`, `IN_PROGRESS`, `WAITING_REVIEW`, `TESTING`, `NEEDS_CHANGES`, `BLOCKED`, `DONE`, `CANCELLED`), o limite de 3 iterações e os comandos exatos de build e teste da stack escolhida na Definition of Done (DoD).

### 3.2 `.ai/workflow-state.md`
Inicialize com:
- **Project:** `<Nome do Projeto>`
- **Current Phase:** `00 - Preparação do Harness e Fundação`
- **Current Task:** `T00.01 - Criar e validar estrutura do Harness e Clean Architecture`
- **Workflow Status:** `DONE` (após gerar e validar os arquivos)
- **Active Agent:** `MAESTRO`
- **Correction Iteration:** `0/3`

### 3.3 `docs/templates/`
Gere os 5 templates oficiais do Harness:
1. `adr-template.md` (`ADR-XXXX`, Status, Context, Options, Decision, Consequences, Security Impact).
2. `agent-report-template.md` (`Agent`, `Phase`, `Task`, `Status`, `Iteration`, Resumo, Arquivos, Decisões, Critérios de Aceite, Comandos Executados, Evidências).
3. `change-request-template.md` (`Iteration 1/3..3/3`, `Responsible agent`, `Origin`, `Severity`, Finding, Evidence, Expected, Required Correction).
4. `phase-completion-template.md` (Tarefas concluídas, critérios da fase, evidências, ADRs, aprovação humana).
5. `task-template.md` (`TASK-XX.XX`, Objective, Scope Included/Excluded, Business Rules, Acceptance Criteria `AC-01`, Evidence Required).

---

## 4. Inicialização Real da Stack em `src/` e `tests/`

Além dos arquivos Markdown de governança, inicialize o esqueleto real da linguagem escolhida (ex: se for `.NET`, crie a Solution `.sln` e os projetos `.csproj` com as referências corretas `Domain <- Application <- Infrastructure` e `Web -> Application`; se for `Node/TS` ou `Python`, crie os pacotes/módulos equivalentes) e rode o primeiro build/teste para comprovar que a Fase 00 nasceu verde!
