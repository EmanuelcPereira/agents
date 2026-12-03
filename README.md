# Agents

Instruções e agentes de IA para **analisar projetos de software**: gerar as regras do projeto, a documentação e uma auditoria técnica (segurança com OWASP Top 10:2025, performance, qualidade, testes, arquitetura). Funcionam com qualquer LLM; há adaptadores prontos para o Claude Code.

> **É uma LLM lendo isto?** Vá para [`AGENTS.md`](AGENTS.md).

## O que tem aqui

| Ferramenta | Faz | Spec | Guia |
|---|---|---|---|
| `rules-generator` | Gera o `.rules` do projeto (regras verificáveis, derivadas de evidência) | [`specs/rules-generator.md`](specs/rules-generator.md) | [`docs/rules-generator.md`](docs/rules-generator.md) |
| `docs-generator` | Gera `docs/` (pt-BR) e propõe a revisão do README | [`specs/docs-generator.md`](specs/docs-generator.md) | [`docs/docs-generator.md`](docs/docs-generator.md) |
| `project-analyzer` | Audita (ferramentas automáticas + auditores + verificação independente) e gera relatórios de débitos técnicos, só locais | [`specs/project-analyzer.md`](specs/project-analyzer.md) | [`docs/project-analyzer.md`](docs/project-analyzer.md) |

**Ordem de uso num projeto:** `rules-generator` → `docs-generator` → `project-analyzer`. O `.rules` é o critério das etapas seguintes. Detalhes em [`docs/pipeline.md`](docs/pipeline.md).

## Estrutura

```
.
├── AGENTS.md              # porta de entrada para qualquer LLM
├── README.md              # este arquivo
├── specs/                 # instruções agnósticas de LLM (fonte única da verdade)
│   ├── rules-generator.md
│   ├── docs-generator.md
│   ├── project-analyzer.md
│   └── project-analyzer/  # módulos: políticas, referências, auditores, templates
├── profiles/              # perfis de stack (usados pelo rules-generator)
│   └── nestjs-nextjs-clean.md
├── adapters/              # invólucros finos por ferramenta
│   └── claude-code/       # subagentes do Claude Code (mesmo nome do spec)
└── docs/                  # guias: instalação, uso manual, pipeline, detalhes por spec
```

Regra de organização: a lógica mora em `specs/`; um adapter só define o contrato de execução da ferramenta e aponta para o spec de mesmo nome. Para suportar outra ferramenta, crie `adapters/<ferramenta>/` sem alterar os specs. Cada spec abre com um cabeçalho padrão (`objetivo`, `entrada`, `saida`, `pre_requisito`, `proximo_passo`, `interacao`).

## Como usar

| Seu caso | Caminho |
|---|---|
| Claude Code, com subagentes | [`docs/instalacao.md`](docs/instalacao.md), depois invoque o agente informando o `caminho` do projeto |
| Qualquer outra LLM (terminal, IDE, chat web) | [`docs/uso-manual.md`](docs/uso-manual.md): cole o spec e informe o projeto-alvo |

## Privacidade dos relatórios

Os relatórios do `project-analyzer` (Markdown, `achados.json`, SARIF e SBOM) descrevem vulnerabilidades reais. Ficam **somente em pasta local do usuário**, fora do projeto auditado e de qualquer repositório Git, em caminho resolvido em tempo de execução (Linux, macOS e Windows). Nunca versione. O código do projeto auditado só é executado dentro de container isolado, salvo confirmação explícita do usuário.

## Roadmap (ainda não implementado)

Agentes inspetores que consomem o `.rules` gerado:

| Agente | Objetivo |
|---|---|
| Inspetor de arquitetura | Violações de fronteira entre camadas e módulos, dependências circulares, desvio do padrão arquitetural confirmado |
| Inspetor de regras | Aderência a cada regra do `.rules` (por ID, nível e escopo), com evidência `arquivo:linha` |
| Inspetor de segurança | Coberto em parte pelo `project-analyzer`, que já verifica as regras de `[SEGURANÇA]` e `[ANTIPADRÕES_PROIBIDOS]` do `.rules` por ID |
| Inspetor de boas práticas | Complexidade, tamanho de função, testes, performance e legibilidade |

## Estado

Os specs, os agentes e o perfil NestJS/Next/Clean ainda não foram testados em projetos reais. Ajuste conforme os resultados dos primeiros usos.
