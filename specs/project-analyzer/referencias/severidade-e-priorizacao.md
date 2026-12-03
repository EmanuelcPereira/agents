# Referência: confiança, severidade e prioridade

Três eixos independentes:
- **Confiança:** quão certo é o achado.
- **Severidade:** quão grave é, se for explorado ou se acontecer.
- **Prioridade:** o que corrigir primeiro.

## 1. Confiança

| Nível | Quando usar | Restrições |
|---|---|---|
| **Confirmado** | Fluxo rastreado da origem ao destino sem mitigação no caminho; ou trecho vulnerável lido por inteiro, sem dependência de contexto externo; ou reproduzido localmente (teste ou benchmark, nos modos `isolado`/`local`); ou CVE numa versão instalada confirmada no lockfile | |
| **Provável** | Padrão inseguro lido, com o fluxo não rastreado até o fim. Dizer onde o rastreio parou (ex.: injeção de dependência não resolvida, chamada dinâmica) | No máximo P1 |
| **Suspeito** | Indício que exige validação humana | Nunca Crítico; no máximo P2 |

Performance só é Confirmado com medição reproduzida localmente. Sem medição, é no máximo Provável.

## 2. Severidade de segurança

Usar CVSS v4.0 (preferido) ou v3.1 quando existir nota base, como nas CVEs. Registrar vetor e nota. Sem CVSS, aplicar:

| Severidade | Critério | Exemplos |
|---|---|---|
| Crítico | Exploração remota sem autenticação, com impacto em dados ou execução | RCE, SQL injection em rota pública, credencial de produção exposta |
| Alto | Exige autenticação comum ou uma condição simples | IDOR entre usuários, XSS armazenado, SSRF autenticado |
| Médio | Exige condições específicas (interação da vítima, configuração particular, acesso à rede interna) | XSS refletido com CSP parcial, CSRF em ação de baixo impacto |
| Baixo | Hardening, boa prática, defesa em profundidade | Header ausente sem vetor de exploração direto |

## 3. Severidade nas outras áreas

| Área | Crítico | Alto | Médio | Baixo |
|---|---|---|---|---|
| Performance | Indisponibilidade, falta de memória ou degradação severa sob carga normal | Degradação perceptível num fluxo principal (N+1 na listagem principal, event loop bloqueado em rota frequente) | Ineficiência em fluxo secundário ou só sob carga alta | Micro-otimização |
| Qualidade | Defeito latente que causa comportamento errado (catch vazio em fluxo crítico) | Complexidade ou duplicação em módulo crítico que impede manutenção segura | Violação em módulo comum | Estilo, nomenclatura |
| Testes | Fluxo crítico (autorização, pagamento, dados pessoais) sem nenhum teste | Fluxo crítico sem testes negativos ou de erro | Cobertura abaixo da meta em módulo comum | Lacunas rumo a 100% |
| Arquitetura | Violação que expõe dados ou impede uma correção de segurança (ex.: autorização espalhada pela UI) | Dependência circular ou infraestrutura no domínio em módulo central | Inconsistência local | Organização de pastas |

## 4. Fatores de prioridade

| Fator | Fonte | Valores |
|---|---|---|
| Confiança | seção 1 | Confirmado, Provável, Suspeito |
| Exposição | `superficie.json` | internet sem autenticação > internet com autenticação > interna. `desconhecida` conta como internet |
| Criticidade de negócio | `ficha.contexto_negocio` | o achado está ou não num fluxo crítico |
| Exploração ativa | catálogo CISA KEV: `https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json` | CVE presente ou ausente |
| Probabilidade de exploração | EPSS: `https://api.first.org/data/v1/epss?cve=<CVE>` | alta se EPSS ≥ 0,1 |
| Alcançabilidade (dependências) | govulncheck; nas demais stacks, verificar se o pacote e a função vulnerável são importados e chamados | `sim`, `nao`, `desconhecida`. `desconhecida` conta como `sim` |

Consultas a KEV e EPSS enviam apenas o identificador CVE, permitido por P4.

## 5. Prioridade

| Prioridade | Regra (vale a primeira que se aplicar) |
|---|---|
| **P0: corrigir já** | Crítico ou Alto, Confirmado, exposto à internet ou em fluxo crítico; CVE no KEV com alcançabilidade `sim`; credencial aparentemente real no código ou no histórico |
| **P1: próximo ciclo** | Demais Crítico e Alto Confirmados ou Prováveis; Médio Confirmado em fluxo crítico exposto; CVE com EPSS alto e alcançável |
| **P2: planejar** | Médio; Alto em dependência com alcançabilidade `nao`; qualquer Suspeito |
| **P3: oportunidade** | Baixo |

Ajustes:
- Dependência com alcançabilidade `nao` mantém a severidade CVSS, mas a prioridade não passa de P2.
- Fora da área de segurança, exposição e KEV não se aplicam: P0 = Crítico Confirmado em fluxo crítico; P1 = demais Crítico e Alto; P2 = Médio; P3 = Baixo.

Ordenação nos relatórios: prioridade, depois severidade, depois confiança.
