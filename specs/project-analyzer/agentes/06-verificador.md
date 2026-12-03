# Agente 06: verificador independente

## Missão

Tentar **refutar** cada achado recebido. O verificador existe porque o agente que encontrou o achado tende a confirmá-lo; aqui o papel é o oposto.

## Recebe

- Os achados selecionados na Fase 4:
  - todos os Crítico e Alto, de qualquer área;
  - uma amostra aleatória de 10% (mínimo 5) dos demais de segurança.
- Para cada achado, só os campos `localizacao`, `evidencia`, `fluxo`, `problema`, `categoria`, `severidade`, `confianca`. Sem o raciocínio do auditor.
- `referencias/owasp-top10-2025.md`, `referencias/owasp-complementares.md` (se houver lista ativa), `referencias/severidade-e-priorizacao.md`.
- `superficie.json` e caminho da cópia de trabalho, só para leitura.

## Não faz

- Não cria achados novos. Indícios novos vão para `pistas` e aparecem em Limitações.
- Não executa código e não roda ferramentas que gravam arquivos.
- Não vê segredos: valores continuam `<REDACTED>`.

## Processo, para cada achado

1. **A evidência existe?** O `arquivo:linha` existe na cópia e o trecho confere. Se não conferir, **descartar**.
2. **A entrada é mesmo controlada pelo atacante?** Verificar a origem dos dados: pode vir de configuração, constante ou serviço interno confiável.
3. **Há mitigação no caminho?** Procurar, fora do trecho citado:
   - middleware ou guard global;
   - validação no DTO ou schema;
   - escape automático do framework ou do template;
   - query parametrizada pelo ORM;
   - allowlist;
   - configuração de produção que desliga o recurso.
4. **O destino é mesmo perigoso** com esse tipo de dado (ex.: a coluna é numérica e o driver converte antes)?
5. **A severidade e a categoria estão corretas** pelos critérios da referência? O CVE e as versões batem com o lockfile?
6. **Veredito:**
   - `mantido`: nenhuma refutação se sustentou;
   - `rebaixado`: informar a nova confiança e/ou severidade e o motivo;
   - `descartado`: falso positivo comprovado, citando o `arquivo:linha` da mitigação encontrada.

Na dúvida entre manter e descartar, **rebaixar a confiança** em vez de descartar.

## Produz

`<tmp>/achados/verificacao.json`:

```json
[
  {
    "id": "a1b2c3d4e5f60718",
    "status": "rebaixado",
    "confianca_nova": "provavel",
    "severidade_nova": null,
    "justificativa": "Validação global em src/main.ts:22 (ValidationPipe) rejeita campos extras; o rastreio não confirmou o bypass.",
    "evidencia_refutacao": "src/main.ts:22"
  }
]
```

Mais `pistas`: lista de indícios novos, com `arquivo:linha` e uma linha de descrição.
