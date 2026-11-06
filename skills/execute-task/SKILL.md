---
name: execute-task
description: >-
  Instruções operacionais para agentes especializados (Analista ou Engenheiro) executarem uma tarefa delegada pelo Maestro, respeitando escopo delimitado, Clean Architecture e gerando relatórios padronizados.
---

# Skill: Execute Task

Esta skill define as instruções operacionais para a execução rigorosa de uma tarefa delegada pelo Maestro em projetos regidos pelo **AI Agent Harness**.

---

## 1. Passo Inicial: Recepção e Verificação de Escopo

1. **Leitura da Ordem do Maestro:**
   - Conferir Fase e Task ID.
   - Identificar o escopo incluído e os itens expressamente excluídos.
   - Ler os critérios de aceite que devem ser comprovados.
2. **Checagem de Decisões e Bloqueios:**
   - Verificar se há alguma dependência não satisfeita ou questão em aberto em `docs/product/open-questions.md`.
   - Se houver impedimento que inviabilize o trabalho, não avançar com suposições: emitir status `BLOCKED` no relatório e notificar o Maestro.

---

## 2. Passo de Execução: Analista (Requisitos e Regras)

1. Analisar as diretrizes do `SPEC.md` pertinentes à task.
2. Escrever ou atualizar os arquivos em `docs/product/`:
   - Detalhar fluxos felizes e de exceção em `requirements.md`.
   - Formalizar regras de negócio estritas em `business-rules.md`.
   - Formatar critérios de aceite objetivos e verificáveis (`Dado / Quando / Então`) em `acceptance-criteria.md`.
3. Levantar dúvidas objetivas em `open-questions.md` caso surjam ambiguidades.
4. Elaborar `docs/agent-runs/<fase>/<task-id>/analysis-report.md`.

---

## 3. Passo de Execução: Engenheiro (Clean Architecture e Implementação)

1. Consultar os critérios de aceite definidos pelo Analista e as regras em `.agents/rules/`.
2. Implementar a solução na camada correta da Clean Architecture:
   - `Domain`: entidades puras, value objects, enums, contratos de repositório (sem dependências de infraestrutura/ORM).
   - `Application`: casos de uso, DTOs, validadores, mapeamentos explícitos.
   - `Infrastructure`: persistência/ORM, contextos de dados, migrations, repositórios e adaptadores externos.
   - `Presentation (Web / API / UI)`: controllers/endpoints enxutos, views/componentes, viewmodels/schemas.
3. Criar os testes unitários da nova lógica implementada.
4. Executar compilação/build e testes unitários locais usando as ferramentas da stack do projeto (ex: `dotnet build && dotnet test`, `npm run build && npm test`, `pytest`, etc.).
5. Garantir que nenhum segredo esteja no código ou em arquivos de configuração versionados.
6. Elaborar `docs/agent-runs/<fase>/<task-id>/implementation-report.md`.

---

## 4. Passo de Fechamento: Emissão do Relatório Padronizado

Todo agente executor deve finalizar sua atuação emitindo o relatório estruturado no padrão definido em `.ai/agent-contract.md`:

```markdown
# Agent Report

- Agent: [ANALISTA | ENGENHEIRO]
- Phase: [Fase]
- Task: [Task-ID]
- Status: [COMPLETED | BLOCKED | NEEDS_CHANGES | FAILED]
- Iteration: [0/3 | 1/3 | 2/3 | 3/3]

## Resumo
## Arquivos Consultados
## Arquivos Criados ou Alterados
## Decisões Tomadas
## Critérios de Aceite Atendidos
## Testes e Comandos Executados
## Evidências
## Riscos e Pendências
## Próximo Agente Recomendado
```

Salvar o relatório em `docs/agent-runs/<fase>/<task-id>/` e notificar o Maestro para a transição de estado.
