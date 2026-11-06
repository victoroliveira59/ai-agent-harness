# AI Agent Harness

Plugin global do **Google Antigravity** que implementa a arquitetura multiagente determinística e agnóstica de stack para desenvolvimento de software com Clean Architecture.

## O que este Plugin inclui

1. **Regras Globais (`rules/AGENTS.md`)**:
   - Princípios do Harness (1 task por vez, DoR/DoD, evidência real obrigatória, ADRs, segurança OWASP e guardrail de 3 rodadas de correção).
   - Clean Architecture agnóstica de stack (`Domain <- Application <- Infrastructure` + `Presentation`).
   - Gatilho automático para perguntar a stack e rodar o bootstrap ao iniciar novos projetos.

2. **5 Agentes Especializados (`agents/`)**:
   - `maestro`: Orquestrador, máquina de estados e controle de DoR/DoD.
   - `analista`: Engenharia de requisitos, regras de negócio e critérios de aceite testáveis.
   - `engenheiro`: Implementação em Clean Architecture e testes unitários na stack escolhida.
   - `tester`: Execução empírica de testes automatizados e validação de bordas/invariantes.
   - `revisor`: Auditoria independente de diffs, arquitetura e segurança OWASP.

3. **5 Skills Operacionais (`skills/`)**:
   - `init-project`: Pergunta a stack tecnológica e faz o scaffold completo (`.ai/`, `.agents/`, `docs/`, `templates/`, `src/`, `tests/`, `AGENTS.md`, `SPEC.md`).
   - `maestro-orchestration`: Protocolo de abertura, delegação sequencial e limite de 3 iterações.
   - `execute-task`: Fluxo de execução para Analista e Engenheiro.
   - `validate-task`: Fluxo de validação para Tester e Revisor.
   - `release-project`: Checklist de 10 pontos para encerramento de fases e release.
