# docs-generator

Spec: [`specs/docs-generator.md`](../specs/docs-generator.md) · Agente: [`adapters/claude-code/docs-generator.md`](../adapters/claude-code/docs-generator.md)

Gera a pasta `docs/` de um projeto existente, em pt-BR, como **complemento** ao `.rules` (o `.rules` diz como o agente deve agir; `docs/` explica como o projeto funciona e como operá-lo). Só cria o documento que tem evidência no projeto: arquitetura, instalação, configuração, build/deploy, API, módulos etc.

## Princípios

- **`.rules` manda:** `docs/` complementa e não duplica; conflito é reportado, não "corrigido".
- **Checkpoint em duas etapas:** primeiro recon e plano; a escrita só começa após confirmação.
- **README intacto até a confirmação:** o gerador cria `docs/REVISAO_README.md` com um patch proposto; só aplica o patch no `README.md` depois que o usuário lê e confirma, e então remove a revisão.
- **Rastreabilidade:** toda afirmação vem de arquivo do projeto ou fonte oficial; todo comando documentado foi executado.
- **Sem commit, branch ou push.**

## Uso como agente (três passadas)

| Passada | `modo` | O que faz |
|---|---|---|
| 1 | `planejar` | Somente leitura. Devolve resumo, tabela de docs propostos, diff do bloco para o `.rules`, lacunas do README, perguntas e `estado` |
| 2 | `gerar` | Só com `confirmacao` do usuário. Escreve `docs/`, gera `REVISAO_README.md`, valida. Não toca no `README.md` |
| 3 | `aplicar-readme` | Só com `confirmacao` (`sim` / `ajustar: ...` / `não`). Aplica o patch, valida links e remove a revisão |

Pré-requisito: `.rules` do projeto-alvo (rode o `rules-generator` antes).
