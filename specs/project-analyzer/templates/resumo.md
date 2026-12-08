# Resumo da auditoria: {{nome}}

> ⚠️ **CONFIDENCIAL.** Este conjunto de relatórios descreve vulnerabilidades exploráveis. Não versionar, não anexar em tickets públicos, não compartilhar fora da equipe responsável. Retenção recomendada: {{descartar após a correção dos P0/P1 ou em até N dias}}.
>
> Projeto: {{nome}} | Tipo: {{tipo}} | Stack: {{linguagens e frameworks}} | Commit: {{sha}} | Modo de execução: {{modo}} (imagem {{imagem@digest}}) | Interação: {{interativo/autonomo}} | Data: {{AAAA-MM-DD HH:mm}}

## Visão geral

| Área | Crítico | Alto | Médio | Baixo | Total | Novos | Corrigidos |
|---|---|---|---|---|---|---|---|
| Segurança | | | | | | | |
| Performance | | | | | | | |
| Qualidade | | | | | | | |
| Testes | | | | | | | |
| Arquitetura | | | | | | | |
| **Total** | | | | | | | |

| P0 | P1 | P2 | P3 |
|---|---|---|---|
| | | | |

Baseline: {{data e pasta da execução anterior | nenhuma}}

Suprimidos por decisão do usuário: {{n}} (fora das contagens; ver `decisoes.json`) · Marcações ignoradas: {{ids ou "nenhuma"}}

## Top 10 por risco

| # | Prioridade | Severidade | Confiança | Área | Título | Local |
|---|---|---|---|---|---|---|

## Matriz OWASP Top 10:2025

| Categoria | Situação | Achados | O que foi verificado / motivo |
|---|---|---|---|
| A01:2025 Broken Access Control | | | |
| A02:2025 Security Misconfiguration | | | |
| A03:2025 Software Supply Chain Failures | | | |
| A04:2025 Cryptographic Failures | | | |
| A05:2025 Injection | | | |
| A06:2025 Insecure Design | | | |
| A07:2025 Authentication Failures | | | |
| A08:2025 Software or Data Integrity Failures | | | |
| A09:2025 Security Logging and Alerting Failures | | | |
| A10:2025 Mishandling of Exceptional Conditions | | | |

<!-- Repetir uma matriz por lista complementar ativa (API, Mobile, LLM). -->

## Cobertura

### Ferramentas

| Ferramenta | Versão | Escopo | Situação | Achados brutos | Confirmados | Falsos positivos |
|---|---|---|---|---|---|---|

### Revisão manual

- Estratégia de amostragem: {{…}}
- Entradas da superfície de ataque analisadas: {{n de N}}
- Fluxos críticos de negócio analisados: {{lista}}

### Verificação independente

| Recebidos | Mantidos | Rebaixados | Descartados |
|---|---|---|---|

### Testes

Meta: {{x}}% (fonte: {{.rules | stack | padrão}}) · Medida: {{y}}% {{(estimada)}}

## Dependências e licenças

- SBOM: `sbom.cdx.json` ({{n}} componentes)
- Licenças que exigem atenção: {{lista ou "nenhuma"}}

## Contexto de negócio

{{respostas do operador ou "inferido", com a ressalva}}

## Limitações globais

- {{…}}

## Decisões humanas pendentes

- {{ex.: autorizar o modo local para rodar os testes de integração; confirmar se o endpoint X é interno}}

---
Arquivos desta execução: `security.md`, `performance.md`, `quality.md`, `test-coverage.md`, `architecture.md`, `achados.json`, `achados.sarif`, `sbom.cdx.json`
