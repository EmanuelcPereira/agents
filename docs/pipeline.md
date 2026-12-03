# Pipeline de uso

Três specs, uma ordem. Cada etapa consome o que a anterior produziu no **projeto-alvo**.

```
projeto-alvo ──► rules-generator ──► docs-generator ──► project-analyzer
                     │                    │                    │
                  .rules              docs/ + revisão     relatórios locais
                (critério de todos)   do README           (fora do repositório)
```

| Etapa | Spec | Consome | Produz | Interação com o usuário |
|---|---|---|---|---|
| 1 | `specs/rules-generator.md` | código do projeto, `profiles/` | `.rules` + pontes (`CLAUDE.md`, `AGENTS.md`...) | checkpoint antes de gerar |
| 2 | `specs/docs-generator.md` | `.rules`, código | `docs/`; `README.md` só após confirmação | checkpoint do plano e do README |
| 3 | `specs/project-analyzer.md` (+ módulos em `specs/project-analyzer/`) | `.rules` (recomendado), código | relatórios, `achados.json`, SARIF e SBOM em pasta local | perguntas opcionais sobre fluxos críticos; confirmação para executar código fora de container (somente leitura no projeto) |

## Regras da ordem

- `docs-generator` sem `.rules` avisa e segue só com evidência do código. O resultado é mais pobre; rode o `rules-generator` antes.
- `project-analyzer` funciona sem `.rules`, mas perde as metas e regras do projeto como critério.
- Reexecute cada etapa após mudança relevante (stack, arquitetura). Todas têm modo de atualização idempotente ou geram pasta nova por execução.

## Onde cada saída fica

| Saída | Local | Versionar? |
|---|---|---|
| `.rules`, pontes | raiz do projeto-alvo | sim |
| `docs/` | projeto-alvo | sim |
| Relatórios de auditoria | pasta local do usuário (`<HOME>/agents-reports/<app>/<data>/` ou `relatorios_dir`) | **nunca**: contêm vulnerabilidades reais |
