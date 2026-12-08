# {{Especialidade}}: débitos técnicos

> ⚠️ **CONFIDENCIAL.** Este relatório descreve vulnerabilidades e falhas exploráveis. Não versionar, não anexar em tickets públicos, não compartilhar fora da equipe responsável.
>
> Projeto: {{nome}} | Tipo: {{tipo}} | Framework: {{framework}} | Commit: {{sha ou n/a}}{{ — árvore com alterações não commitadas}} | Modo de execução: {{estatico/isolado/local}} | Data: {{AAAA-MM-DD}}

## Resumo

| | Crítico | Alto | Médio | Baixo | Total |
|---|---|---|---|---|---|
| Achados | | | | | |
| Novos desde {{data da baseline}} | | | | | |

| P0 | P1 | P2 | P3 | Descartados na verificação | Falsos positivos de ferramenta |
|---|---|---|---|---|---|
| | | | | | |

## Achados

Para encerrar um achado, marque uma das caixas e escreva a justificativa na mesma linha. **Não vou corrigir** o retira das próximas execuções; **Corrigido** é conferido no código e reabre o achado se o problema continuar.

<!-- Ordem: prioridade → severidade → confiança. Repetir o bloco abaixo para cada achado. -->

### [{{P0}}][{{CRÍTICO}}] {{Título}}: `{{arquivo.ext:linha}}`

- [ ] **Corrigido** · **Justificativa:**
- [ ] **Não vou corrigir** · **Justificativa:**
- **ID:** `{{id}}` · **Situação:** {{novo | persistente | reaberto}}
- **Confiança:** {{Confirmado | Provável | Suspeito}} · **Verificação independente:** {{mantido | rebaixado (motivo) | não verificado}}
- **Categoria:** {{OWASP A0X:2025}} · {{CWE-NNN}} · {{API1:2023, se houver}} <!-- só segurança, ou achados de outra área com impacto de segurança -->
- **Origem:** {{ferramenta `regra` | revisão manual | ambos}}
- **Regra do `.rules`:** {{ID, se houver}}

**Problema:** {{descrição objetiva, com a evidência lida}}

```{{lang}}
{{trecho de evidência, até 15 linhas, segredos como <REDACTED:tipo>}}
```

**Fluxo:** <!-- quando houver -->
1. `{{arquivo:linha}}`: {{origem do dado}}
2. `{{arquivo:linha}}`: {{passo intermediário}}
3. `{{arquivo:linha}}`: {{destino sensível}}

**Dependência:** <!-- quando houver --> `{{pacote}}` {{instalada}} → {{corrigida}} · {{CVEs}} · KEV: {{sim/não}} · EPSS: {{0,00}} · Alcançável: {{sim/não/desconhecida}} · CVSS {{versão}} {{nota}} (`{{vetor}}`)

**Impacto:** {{o que pode acontecer se não for corrigido}}

**Solução:** {{passos de correção; para segredos, incluir a rotação}}

```{{lang}}
{{código corrigido}}
```

**Esforço:** {{P | M | G}}

---

## Descartados na verificação independente

| ID | Título | Motivo | Mitigação encontrada |
|---|---|---|---|

## Corrigidos ou não reavaliados desde a última execução

| ID | Título | Situação |
|---|---|---|
| | | corrigido / nao-reavaliado |

## Limitações

- {{o que não foi verificado e por quê: ferramenta indisponível, teste que exige serviço externo, rastreio interrompido, arquivos fora da amostra etc.}}

---
Total: {{N}} achados | Gerado em: {{AAAA-MM-DD HH:mm}}
