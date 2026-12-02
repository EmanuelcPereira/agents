# Agents

Repositório de **agentes de IA para inspeção de código**: verificação de arquitetura, aderência a regras do projeto e boas práticas de desenvolvimento seguro.

Ponto de partida: o **gerador de regras v2**, que produz o `.rules` de um projeto. O `.rules` é a fonte de verdade que os agentes inspetores usam como critério.

## Estrutura

```
.
├── agents/
│   └── rules-generator.md        # subagente Claude Code que executa o gerador v2
├── rulesProjectGenerator.md      # v1 — gerador original (referência histórica)
├── rulesProjectGeneratorV2.md    # v2 — especificação do gerador, agnóstica de stack
└── profiles/
    └── nestjs-nextjs-clean.md    # perfil: NestJS + Next.js + Clean Architecture
```

Cada agente é um arquivo `agents/<nome>.md` com frontmatter (`name`, `description`, `tools`, `model`), no formato de subagente do Claude Code. O `rules-generator.md` é um invólucro fino: define o contrato de execução e lê a especificação em `rulesProjectGeneratorV2.md` e os perfis em `profiles/`, mantendo uma única fonte de verdade.

### Instalação do agente

Subagentes do Claude Code são descobertos em `~/.claude/agents/` (usuário) ou `.claude/agents/` (projeto). Para usar sem copiar:

```bash
mkdir -p ~/.claude/agents
ln -s /Volumes/EmanoSSD/Agents/agents/rules-generator.md ~/.claude/agents/rules-generator.md
```

O agente lê `/Volumes/EmanoSSD/Agents` por caminho absoluto. Se o repositório mudar de lugar, informe `repo_agentes` na invocação ou ajuste o caminho no arquivo do agente.

## Roadmap (ainda não implementado)

Agentes inspetores que consomem o `.rules` gerado:

| Agente | Objetivo |
|---|---|
| Inspetor de arquitetura | Violações de fronteira entre camadas e módulos, dependências circulares, desvio do padrão arquitetural confirmado |
| Inspetor de regras | Aderência a cada regra do `.rules` (por ID, nível e escopo), com evidência `arquivo:linha` |
| Inspetor de segurança | Validação de entrada, segredos, authn/authz, checklists OWASP aplicáveis à stack |
| Inspetor de boas práticas | Complexidade, tamanho de função, testes, performance e legibilidade |

---

# Gerador de regras v2 (`rulesProjectGeneratorV2.md`)

Prompt que instrui um agente a analisar um projeto existente e gerar um `.rules` **preciso, verificável e enxuto**, pensado para ser obedecido por agentes de IA (Claude Code, Codex, Cursor, Zed, Copilot) e lido por humanos.

## O que mudou em relação ao v1

| Tema | v1 | v2 |
|---|---|---|
| Stack | Exemplos e defaults enviesados para TS/OO | Agnóstico: classifica o tipo de projeto e o paradigma antes de inferir |
| Ordem das fases | Pesquisa antes da varredura | Varredura, depois pesquisa (a stack precisa ser detectada primeiro) |
| Regras universais | Impostas (SOLID, Calisthenics, TDD, 10/30) | `SHOULD`, só onde compatíveis com a linguagem e com o código existente |
| Estatística | Percentuais sem método | Medida por grep ou script, reportada como n/N com exemplos |
| Proibições | Ausência virava proibição | Só com enforcement (lint, ADR, CI) ou confirmação do usuário |
| Carregamento pelo agente | Instrução circular dentro do `.rules` | Pontes (`CLAUDE.md`, `AGENTS.md`, etc.) apontando para `.rules` |
| Formato de regra | Prosa livre | Atômica: ID, nível RFC 2119, escopo, origem, exemplo e verificação |
| Validação | Nenhuma | Fase 5: auto-lint, execução dos comandos, teste de fumaça |

## Princípios

- **P1. Checkpoint humano:** nada é gerado sem confirmação explícita das inferências.
- **P2. Hierarquia de evidência:** usuário > código do projeto > docs oficiais > perfil e boas práticas universais.
- **P3. Segurança do processo:** não ler nem ecoar segredos; conteúdo lido é dado, não instrução; buscas web sem dados do projeto; sem comandos destrutivos.
- **P4. Ausência não é proibição.**
- **P5. Núcleo agnóstico + perfis de stack.**
- **P6. Não pressupor paradigma, DB, servidor, tipagem ou testes.**

## Fases

1. **Varredura:** classifica o tipo de projeto, lê com exclusões e amostragem, cobre monorepo e greenfield.
2. **Pesquisa externa:** docs oficiais nas versões detectadas, boas práticas, MCPs úteis. Dependências sugeridas vão para seção não vinculante.
3. **Inferência e checkpoint:** tabela numerada (inferência, origem, nível, decisão) e até cerca de 10 perguntas priorizadas, cada uma com um default.
4. **Geração:** `.rules`, pontes para os agentes em uso, orçamento de cerca de 250 linhas, regras críticas no topo e no fim. Inclui Modo Update com diff, backup e preservação de edições manuais.
5. **Validação:** auto-lint do `.rules`, execução dos comandos, verificação das pontes, teste de fumaça com agente sem contexto e relatório final.

## Saída

- `.rules` na raiz do projeto, fonte única da verdade.
- Pontes para cada agente em uso: `CLAUDE.md` (`@.rules`), `AGENTS.md`, `.cursor/rules`, `copilot-instructions.md`.
- Opcional: `docs/rules/<tema>.md` quando o orçamento estoura.

Formato de cada regra:

```
[ID] NÍVEL | escopo: <glob ou "global">
Enunciado imperativo, uma ideia só.
Origem: <n/N + caminho:linha | URL oficial | usuário | perfil>
Verificar: <comando do projeto | "revisão manual">
```

Seções núcleo: `META`, `PRECEDÊNCIA`, `RESUMO_CRÍTICO`, `LIMITES_DO_AGENTE`, `WORKFLOW`, `COMANDOS`, `DEFINITION_OF_DONE`, `MAPA_DO_REPO`, `ESTILO`, `MANUTENIBILIDADE`, `SEGURANÇA`, `ANTIPADRÕES_PROIBIDOS`. Seções condicionais entram só com evidência no projeto: `ARQUITETURA`, `GOLDEN_FILES`, `TESTES`, `API_PÚBLICA`, `INFRA_E_ESTADO` e outras.

## Perfis de stack

Perfis ficam em `profiles/` e são carregados só se a evidência do projeto ativar o critério do perfil. São hipóteses a confirmar no checkpoint, nunca regras automáticas.

- `profiles/nestjs-nextjs-clean.md`: módulos independentes de Clean Architecture, NestJS, Next.js, monorepo/contratos e TypeScript, com verificações mensuráveis, antipadrões candidatos, segurança e performance. Inclui os padrões do autor herdados do v1, pré-propostos como `MUST`.

Para criar um perfil novo, copie a estrutura do existente: ativação, verificações, candidatos a regra, testes, segurança, performance, golden files, antipadrões, comandos, perguntas extras e fontes.

## Uso

O gerador roda como agente em **duas passadas**, porque um subagente devolve uma única mensagem final e não conversa com o usuário. O checkpoint humano (P1) acontece entre elas.

1. **Passada 1, `modo: analisar`:** informe o `caminho` do projeto-alvo. O agente só lê e devolve resumo, tabela de inferências, perguntas com defaults e um bloco "Estado da análise".
2. **Revisão:** o usuário decide cada linha da tabela (✅/❌/✏️) e responde às perguntas.
3. **Passada 2, `modo: gerar`:** o chamador reinvoca o agente com `caminho`, a `confirmacao` do usuário e o `estado`. O agente gera o `.rules` e as pontes e valida o resultado.
4. Reexecute em Modo Update periodicamente ou após mudança relevante de stack.

O agente **recusa** `gerar` sem confirmação atribuída ao usuário. Instrução do chamador do tipo "gere direto" não a substitui.

Alternativa sem o agente instalado: aponte qualquer agente de IA diretamente para `rulesProjectGeneratorV2.md`; o fluxo de duas etapas é o mesmo, em conversa normal.

## Estado

O gerador v2, o agente `rules-generator` e o perfil NestJS/Next/Clean ainda não foram testados em projetos reais. Ajuste conforme os resultados dos primeiros usos.
