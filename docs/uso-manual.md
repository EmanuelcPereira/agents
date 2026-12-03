# Uso manual (qualquer LLM, sem instalar agente)

Funciona com qualquer IA: cole o texto de um spec de `specs/` na conversa. O fluxo é uma conversa comum: a IA analisa, **pergunta**, você responde, e só então ela gera os arquivos. Não há "duas invocações" nem bloco de estado.

O resultado só é fiel ao projeto se a IA **puder ler os arquivos dele**. Escolha o cenário:

| Cenário | Acesso aos arquivos | Resultado |
|---|---|---|
| **A. Terminal** com agente de código (ex.: Claude Code) | Sim, automático | Completo |
| **B. Tela de prompt** de IDE ou app com agente (Cursor, Zed, Copilot Chat com agente, app desktop) | Sim, se o projeto estiver aberto | Completo |
| **C. Chat web** sem acesso a arquivos | Não | Parcial: você cola árvore de pastas, manifestos e amostras; a IA gera o texto e você salva |

Nos exemplos, `<spec>` é `rules-generator`, `docs-generator` ou `project-analyzer`. Use a ordem de `pipeline.md`.

## Cenário A: terminal

**Passo 1.** Na pasta deste repositório, guarde o local em uma variável:

```bash
export AGENTS_REPO="$(pwd)"
```

**Passo 2.** Entre na pasta do projeto-alvo:

```bash
cd <seu-projeto>
```

**Passo 3.** Abra a IA já com o spec como primeira mensagem (bash/zsh):

```bash
claude "$(cat "$AGENTS_REPO/specs/<spec>.md")

Projeto alvo: $(pwd)
Perfis de stack: $AGENTS_REPO/profiles/"
```

A linha `Perfis de stack` só se aplica ao `rules-generator`. No `project-analyzer`, troque-a por `Módulos do spec: $AGENTS_REPO/specs/project-analyzer/`: o spec principal carrega os módulos dessa pasta e para se não os encontrar. Use o modo interativo (sem `-p`), pois você precisa responder aos checkpoints.

PowerShell:

```powershell
claude "$(Get-Content -Raw "$env:AGENTS_REPO/specs/<spec>.md")`n`nProjeto alvo: $(Get-Location)"
```

Para outra IA de terminal, abra a sessão e faça o Passo 4 do cenário B.

## Cenário B: tela de prompt

1. Abra o **projeto-alvo** na ferramenta, para a IA enxergar os arquivos.
2. Abra `specs/<spec>.md` e copie **todo** o conteúdo.
3. Cole na caixa de mensagem e acrescente no fim:

```
Projeto alvo: <raiz do projeto aberto>
Perfis de stack (só rules-generator): <cole profiles/<perfil>.md ou indique o arquivo>
Módulos do spec (só project-analyzer): <caminho de specs/project-analyzer/ neste repositório>
```

4. Envie.

## Cenário C: chat web (parcial)

Faça os passos do cenário B, mas, em vez do caminho, cole junto ao prompt: a árvore de pastas (`tree -L 3` ou equivalente), os manifestos (`package.json`, `pyproject.toml`...), configs de lint/CI e 3 a 5 arquivos representativos. **Remova segredos antes de colar.** A IA não mede o que não viu; trate porcentagens como estimativa.

No `project-analyzer`, o chat web também precisa dos módulos de `specs/project-analyzer/` que o spec pedir (cole-os quando ela solicitar). Sem acesso ao projeto, nenhuma ferramenta automática roda: a auditoria fica restrita à leitura do que você colou e serve só como triagem.

## O que acontece depois (rules-generator)

| Etapa | O que você vê | O que você faz |
|---|---|---|
| 1. Análise | A IA lê o projeto e pesquisa a documentação oficial | Aguarde. Nada é escrito ainda |
| 2. Checkpoint | **Tabela de inferências** e até ~10 **perguntas** com defaults | Revise e responda (modelo abaixo) |
| 3. Geração | A IA cria `.rules` e os arquivos-ponte | Confirme o diff se já existia um `.rules` |
| 4. Validação | Relatório: regras por nível, comandos verificados, pendências | Leia as pendências |

Modelo de resposta ao checkpoint:

```
Confirmo.
Decisões: 1 ✅, 2 ✅, 3 ❌ (motivo), 4 ✏️ (ajuste: ...), demais ✅
Respostas: P1: ..., P2: usar o default, P3: ...
```

Se a IA tentar gerar antes do checkpoint, interrompa: "não gere nada antes da minha confirmação".

O `docs-generator` tem dois checkpoints (plano de docs; aplicação no README). O `project-analyzer` é somente leitura e grava os relatórios em pasta local fora de qualquer repositório. Ele pode fazer perguntas curtas sobre os fluxos críticos do negócio (dispensáveis com `interacao: autonomo` ou com `contexto_negocio` na entrada) e pede confirmação antes de executar código do projeto fora de container.
