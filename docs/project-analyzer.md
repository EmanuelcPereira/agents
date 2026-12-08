# project-analyzer

Spec: [`specs/project-analyzer.md`](../specs/project-analyzer.md) · Módulos: [`specs/project-analyzer/`](../specs/project-analyzer/) · Agente: [`adapters/claude-code/project-analyzer.md`](../adapters/claude-code/project-analyzer.md)

Auditoria técnica somente leitura que gera relatórios de débitos técnicos em pt-BR:
- **Segurança:** OWASP Top 10:2025 e, conforme o tipo de projeto, API Top 10:2023, Mobile Top 10:2024 e LLM Top 10:2025.
- **Também cobre** performance, qualidade, testes e arquitetura.

Todo achado traz:
- `arquivo:linha`;
- nível de confiança (`Confirmado`, `Provável` ou `Suspeito`);
- severidade e prioridade (P0 a P3);
- na segurança, o rótulo `OWASP A0X:2025`.

Achados Crítico e Alto passam por uma verificação independente antes do relatório.

## Como funciona

```text
Fase 0  Preparação ──► estado do Git, pasta de saída, temporário, cópia de trabalho, modo, ficha, baseline
Fase 1  Contexto ────► perguntas de negócio (opcional) + superfície de ataque e matriz de autorização
Fase 2  Ferramentas ─► segredos (árvore + histórico), SAST, SCA, SBOM, IaC, CI, métricas → achados brutos
Fase 3  Auditores ───► 01 segurança · 02 performance · 03 qualidade · 04 testes · 05 arquitetura
Fase 4  Verificador ─► Crítico/Alto + amostra → mantido / rebaixado / descartado
Fase 5  Consolidação ► dedup, prioridade P0–P3, fingerprint, comparação com baseline, MD + JSON + SARIF
Fase 6  Validação ───► evidências, segredos, schema, projeto intacto, permissões, limpeza
```

- **Ferramentas primeiro, modelo depois.** Ferramentas automáticas (Gitleaks, Semgrep, Trivy, OSV-Scanner, Checkov, lizard, jscpd etc.) cobrem todos os arquivos. Os auditores conferem cada resultado no código e revisam o que as ferramentas não alcançam: autorização, lógica de negócio, design.
- **Isolamento.** Testes, build, lint e instalação de dependências executam código do projeto. Por isso rodam numa cópia, dentro do modo escolhido:

| Modo | O que roda | Quando |
|---|---|---|
| `estatico` | Só ferramentas que leem arquivos, sem executar código do projeto | Sem Docker/Podman, ou projeto de origem desconhecida |
| `isolado` | Tudo, em container sem rede na execução, sem capabilities e sem montagens do host | Padrão quando há Docker ou Podman |
| `local` | Tudo, direto na máquina, sobre a cópia | Só com confirmação do usuário naquela execução; nunca pelo agente do Claude Code |

## Onde ficam os relatórios

Eles descrevem vulnerabilidades reais, então **nunca** são gravados no projeto auditado nem em pasta versionável. O caminho é resolvido em tempo de execução, sem depender de SO:

1. `relatorios_dir` informado na invocação;
2. variável `AUDIT_REPORTS_DIR`;
3. padrão: `<diretório pessoal>/agents-reports/<app>/<AAAA-MM-DD-HHmm>/` (`HOME` em Linux/macOS, `USERPROFILE` no Windows).

O agente se recusa a gravar dentro de uma working tree Git e cria a pasta com permissão restrita ao usuário (`chmod 700`; `icacls` no Windows). Ele avisa se a pasta estiver sincronizada na nuvem. No Windows, avisa também se estiver em Downloads, Desktop ou Documents, que costumam ser redirecionadas para o OneDrive.

## Arquivos gerados

| Arquivo | Conteúdo |
|---|---|
| `resumo.md` | Severidades e prioridades por área, top 10, matriz OWASP, cobertura (ferramentas, revisão manual, verificação), limitações, decisões pendentes |
| `security.md` · `performance.md` · `quality.md` · `test-coverage.md` · `architecture.md` | Achados por área (só das áreas auditadas) |
| `achados.json` | Todos os achados, no formato de [`templates/achado.schema.json`](../specs/project-analyzer/templates/achado.schema.json) |
| `achados.sarif` | SARIF 2.1.0, para DefectDojo, code scanning do GitHub e IDEs |
| `sbom.cdx.json` | SBOM CycloneDX das dependências |

Cada achado tem um identificador estável que não depende do número de linha. Isso permite comparar com a execução anterior: `novo`, `persistente`, `reaberto`, `corrigido` ou `não reavaliado`.

## Encerrar um achado

Cada achado dos relatórios por área tem duas caixas. Marque uma e escreva a justificativa na mesma linha:

```text
- [x] **Não vou corrigir** · **Justificativa:** risco aceito, rota só na rede interna
```

| Marca | Próximas execuções |
|---|---|
| **Não vou corrigir** | O achado não aparece mais; o resumo mostra só o total suprimido |
| **Corrigido** | A auditoria confere no código; se o problema continuar, volta como `reaberto` |
| Sem justificativa ou com as duas caixas | Ignorada: o achado continua aberto |

As decisões ficam em `<base>/<app>/decisoes.json`. Para desfazer uma, troque o `tipo` dela para `revogada`. Regras completas: [`politicas/decisoes.md`](../specs/project-analyzer/politicas/decisoes.md).

## Entrada

| Campo | Obrigatório | Descrição |
|---|---|---|
| `caminho` | sim | projeto-alvo |
| `relatorios_dir` | não | pasta base dos relatórios |
| `areas` | não | subconjunto: `seguranca`, `performance`, `qualidade`, `testes`, `arquitetura` |
| `modo_execucao` | não | `estatico`, `isolado` ou `local` |
| `interacao` | não | `interativo` (padrão) ou `autonomo`. O agente do Claude Code é sempre `autonomo` |
| `sensibilidade` | não | `normal` (padrão) ou `alta`: só ferramentas que não enviam dados para fora |
| `contexto_negocio` | não | fluxos críticos, exposição, dados pessoais, partes fora do escopo |
| `baseline` | não | pasta de uma execução anterior |
| `repo_agentes` | não | local deste repositório, se o agente não o achar |

## Requisitos recomendados

- Docker ou Podman, para o modo `isolado`.
- Ferramentas: gitleaks, semgrep, trivy e osv-scanner. Por stack: bandit, gosec, govulncheck, cargo audit, checkov, hadolint, lizard, jscpd, madge. A lista completa, com o que cada uma executa e envia para fora, está em [`referencias/ferramentas.md`](../specs/project-analyzer/referencias/ferramentas.md).

Sem elas, a auditoria roda com cobertura menor, e isso aparece em Limitações.

## O que o `.rules` alimenta

| Seção do `.rules` | Uso na auditoria |
|---|---|
| `[MANUTENIBILIDADE]`, `[TESTES]` | Cobertura mínima e limites de complexidade e tamanho de função |
| `[COMANDOS]` | Comandos `test`, `lint` e `tipos` |
| `[ARQUITETURA]` | Camadas e fronteiras; regras `ARQ-*` violadas viram achados |
| `[SEGURANÇA]`, `[ANTIPADRÕES_PROIBIDOS]` | Regras de segurança do projeto, verificadas por ID |
| `[DOMÍNIO]` | Ajuda a identificar os fluxos críticos |

As configurações da auditoria (áreas, modo, sensibilidade, contexto de negócio) vêm da entrada, não do `.rules`.

## Estrutura dos módulos

```text
specs/project-analyzer.md              orquestrador: princípios P1–P7, fases 0–6, delegação
specs/project-analyzer/
  politicas/
    execucao-isolada.md                cópia de trabalho, modos, container, temporários
    saida-e-sensibilidade.md           pasta de saída, permissões, retenção, busca de segredos
    decisoes.md                        achados encerrados pelo usuário e seu efeito
  referencias/
    ferramentas.md                     ferramentas por categoria e o que cada uma executa/envia
    owasp-top10-2025.md                categorias, links, checklist, focos por stack
    owasp-complementares.md            API, Mobile e LLM Top 10
    severidade-e-priorizacao.md        confiança, severidade (todas as áreas), P0–P3
  agentes/
    01-seguranca.md … 05-arquitetura.md
    06-verificador.md                  verificação independente (tenta refutar)
  templates/
    achado.schema.json                 contrato de cada achado (JSON Schema 2020-12)
    relatorio-especialidade.md
    resumo.md
```

O orquestrador carrega cada módulo só na fase que o usa, e cada auditor recebe só o próprio arquivo e as referências indicadas.

## O que mudou em relação à v1

| Lacuna da v1 | Mudança na v2 |
|---|---|
| Testes, build e auditorias executavam código do projeto sem isolamento | Modos `estatico`/`isolado`/`local`; container sem rede e sem montagens do host; instalação com scripts desativados |
| `--coverage` e instalação gravavam no projeto, contradizendo a regra de só ler | Tudo que grava roda numa cópia de trabalho |
| Detecção dependia da leitura do modelo, com amostragem em monorepos | Fase 2 com ferramentas automáticas cobrindo todos os arquivos |
| Histórico do Git não era verificado | Gitleaks no histórico; segredo no histórico exige rotação |
| Sem análise de fluxo nem superfície de ataque | `superficie.json` com entradas, destinos e matriz de autorização; rastreio origem → destino |
| Priorização só por CVSS | P0–P3 com exposição, alcançabilidade, KEV, EPSS e criticidade de negócio |
| Só o Top 10 genérico | API, Mobile e LLM Top 10, ativados pelo tipo de projeto |
| O mesmo modelo encontrava e validava | Verificador independente para Crítico/Alto e amostra dos demais |
| Saída só em Markdown, sem comparação entre execuções | `achados.json`, SARIF, SBOM e fingerprint estável |
| Ficha no diretório temporário sem permissão nem limpeza | Temporário com nome aleatório, permissão 700 e limpeza garantida |

Também entraram:
- critérios de severidade para performance, qualidade, testes e arquitetura;
- licenças via SBOM;
- verificação de permissão no Windows;
- recomendação de retenção;
- busca de segredos nos próprios relatórios;
- coluna de "dados enviados para fora" por ferramenta;
- dependency confusion e OAuth/OIDC no checklist.

Do analyzer-squad vieram a pergunta ao operador sobre fluxos críticos de negócio e a detecção de robôs/automação.

## Decisões em aberto

1. **Rótulos dos relatórios.** A v1 usava `CRITICAL/HIGH/MEDIUM/LOW`, "issues" e esforço `S/M/L`; a v2 usa pt-BR (`CRÍTICO…`, "achados", `P/M/G`). Se algum processo já lê os relatórios da v1, voltar aos rótulos dela. Os nomes de arquivo já foram mantidos.
2. **Espelho interno de pacotes.** Para `sensibilidade: alta`, a instalação de dependências deveria usar Nexus ou Artifactory numa rede restrita.
3. **Configuração da auditoria no projeto.** Para que contexto de negócio e sensibilidade fiquem no próprio projeto, o `rules-generator` precisaria de uma seção nova (ex.: `[AUDITORIA]`). Hoje esses valores vêm da entrada.
4. **Integração com o GitLab.** O SARIF não entra direto no painel de segurança do GitLab; decidir se vale gerar também o formato nativo.
5. **Modelo do agente do Claude Code.** Continua `sonnet`. O spec recomenda o modelo de maior capacidade para segurança e verificação quando há delegação.
