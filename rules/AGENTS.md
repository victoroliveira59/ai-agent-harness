# Diretrizes Globais de Desenvolvimento — AI Agent Harness

> Regras permanentes e universais para todos os agentes e desenvolvedores.
> Estas regras têm precedência e devem ser obedecidas em todas as fases e tarefas de qualquer projeto regido pelo Harness.

---

## 1. Princípios Fundamentais do Harness

1. **Bootstrap Obrigatório em Novos Projetos:** Quando o usuário iniciar um novo projeto ou o diretório não possuir `.ai/HARNESS.md`, o agente deve **perguntar a stack tecnológica desejada** (caso não informada) e acionar a skill `init-project` para gerar toda a estrutura base (`.ai/`, `.agents/`, `docs/`, `AGENTS.md`, `SPEC.md` e camadas da arquitetura) antes de escrever código de negócio.
2. **Uma task ativa por vez:** Nenhum agente deve executar múltiplas tarefas concorrentemente sem autorização expressa do Maestro.
3. **Execução sequencial por padrão:** O ciclo de entrega segue rigorosamente:
   `Analista` → `Engenheiro` → `Tester` → `Revisor` → `Maestro`.
4. **Sem implementação sem especificação:** Nenhuma linha de código deve ser escrita sem requisitos claros, regras de negócio definidas e critérios de aceite testáveis.
5. **Sem conclusão sem evidência:** Uma tarefa só é declarada `DONE` quando logs, comandos reais de build/teste executados e relatórios comprovarem o resultado. Suposição não é evidência.
6. **Mudanças estritamente rastreáveis:** Toda alteração de arquivo deve estar associada a uma fase e task ativa registrada em `.ai/workflow-state.md` e `.ai/tasks.md`.
7. **Escopo estrito:** Os agentes são proibidos de expandir o escopo deliberadamente ou assumir funcionalidades não solicitadas.
8. **Registro obrigatório de decisões (ADRs):** Decisões técnicas ou de produto de impacto duradouro devem ser registradas em `docs/decisions/` no formato ADR (`ADR-XXXX`).
9. **Segurança por padrão (Security by Design):** Credenciais, segredos, chaves de API e senhas NUNCA devem ser commitados. Validações devem ocorrer no backend, e dados sensíveis devem ser protegidos.
10. **Falha não é sucesso:** Erros de compilação, testes ignorados, testes quebrados ou relatórios incompletos devem resultar em status `FAILED` ou `NEEDS_CHANGES`.
11. **Soberania humana (Human-in-the-Loop):** Decisões de negócio ambíguas, escolha inicial de stack tecnológica, publicação em produção, custos e ações destrutivas requerem obrigatoriamente aprovação humana.

---

## 2. Papéis dos Agentes

- **Maestro (Orquestrador):** Conduz o fluxo, valida pré-condições (DoR), pós-condições (DoD), atualiza estados, delega tasks, controla rodadas de correção e interrompe o fluxo quando necessário. Não codifica funcionalidades de negócio.
- **Analista (Requisitos e Regras):** Refina especificações, detalha regras de negócio, modela jornadas, lista critérios de aceite e mapeia dúvidas pendentes (`docs/product/open-questions.md`). Não codifica.
- **Engenheiro (Arquitetura e Implementação):** Escreve código limpo na stack escolhida do projeto, migrations, testes unitários associados, casos de uso e interfaces seguindo os padrões de Clean Architecture estabelecidos.
- **Tester (Qualidade e Validação):** Valida a implementação de forma empírica e objetiva, executa suites de testes reais via linha de comando, valida cenários negativos, concorrência e bordas, e gera relatórios com evidências reais.
- **Revisor (Revisão Independente):** Inspeciona diffs, segurança (OWASP), padrões de código, aderência à arquitetura limpa e critérios de aceite. Atribui severidades (`CRITICAL`, `HIGH`, `MEDIUM`, `LOW`).

---

## 3. Arquitetura Limpa (Clean Architecture Agnóstica de Stack)

Independente da linguagem ou framework escolhido no início do projeto (.NET, Node/TypeScript, Python, Go, Java, Rust, etc.), a aplicação deve seguir o isolamento de camadas da Clean Architecture:

```text
Domain (Core)
    ↑
Application (Use Cases)
    ↑
Infrastructure (Adapters / Data / External)

Presentation (Web / API / UI / CLI) -> Application
Presentation -> Infrastructure (apenas para Composição / Injeção de Dependência no Startup)
```

1. **Domain:** Entidades puras, Value Objects, Enums, Interfaces de repositório, Exceções e Regras centrais de domínio. Zero dependência externa de frameworks, ORMs ou bibliotecas de infraestrutura.
2. **Application:** Casos de uso / Serviços de aplicação, DTOs, mapeamentos explícitos, validadores de entrada e interfaces de serviços externos.
3. **Infrastructure:** Implementação de banco de dados / ORM, migrations, adaptadores de APIs externas, mensageria, jobs agendados e clientes HTTP.
4. **Presentation (Web / API / UI):** Controllers/Endpoints enxutos, Views/Componentes, ViewModels/Schemas HTTP, autenticação e autorização. Nenhuma regra de negócio na camada de apresentação.

---

## 4. Máquina de Estados e Limite de Rodadas de Correção

- **Estados Oficiais:** `BACKLOG` → `READY` → `IN_PROGRESS` → `WAITING_REVIEW` → `TESTING` → `DONE` (ou `NEEDS_CHANGES`, `BLOCKED`, `CANCELLED`).
- **Autoridade Exclusiva:** Apenas o Maestro altera o estado oficial em `.ai/workflow-state.md` e `.ai/tasks.md`.
- **Guardrail de 3 Iterações:** O limite máximo é de **três rodadas de correção** por task (`1/3`, `2/3` e `3/3`), sem contar a execução inicial.
- **Bloqueio Obrigatório:** Se a task não atingir aprovação na terceira rodada (`3/3`), o Maestro deve marcá-la obrigatoriamente como `BLOCKED` e suspender o avanço até intervenção e decisão humana. É proibido zerar o contador de iterações.

---

## 5. Segurança (OWASP) e Qualidade

1. **Zero Segredos no Git:** Proibição absoluta de versionar chaves, senhas ou tokens. Usar variáveis de ambiente e `.env.example` com placeholders.
2. **Prevenção de Injeção e XSS:** Queries parametrizadas obrigatórias, sanitização de saída, proteção Anti-CSRF (quando aplicável) e validação de assinatura em Webhooks.
3. **Padrão de Relatórios e Idioma:**
   - Toda interação entre agentes segue `.ai/agent-contract.md`.
   - Toda finalização de trabalho gera relatório em `docs/agent-runs/<fase>/<task-id>/<agent>-report.md`.
   - Documentação, comentários e relatórios em **Português do Brasil (pt-BR)**; código-fonte e identificadores seguem as convenções padrão da linguagem escolhida.
