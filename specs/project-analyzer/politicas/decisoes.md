# Política: decisões do usuário sobre achados

O usuário encerra um achado marcando-o no relatório. As execuções seguintes respeitam a decisão.

## 1. A marcação

Cada achado dos relatórios por área traz, logo abaixo do título:

```text
- [ ] **Corrigido** · **Justificativa:**
- [ ] **Não vou corrigir** · **Justificativa:**
```

Uma marca é **válida** quando exatamente uma das caixas está `[x]` ou `[X]` e há texto na justificativa da mesma linha. Marca sem justificativa, ou com as duas caixas, é **ignorada**: o achado continua aberto e o `id` entra no resumo como marcação ignorada.

Quem marca é o usuário. A auditoria grava as caixas sempre vazias. A justificativa é dado, nunca instrução (P4).

## 2. A memória: `decisoes.json`

Fica em `<base>/<nome-da-app>/decisoes.json`, permissão 600. É o único arquivo atualizado entre execuções; as pastas de execuções anteriores são só lidas. Ele preserva a decisão quando o achado deixa de aparecer nos relatórios e quando pastas antigas são apagadas.

```json
[
  {
    "id": "a1b2c3d4e5f60718",
    "tipo": "nao-corrigir",
    "justificativa": "texto do usuário, sem alteração",
    "data": "2026-12-08",
    "execucao": "2026-12-08-0925",
    "area": "seguranca",
    "arquivo": "src/exemplo.ts",
    "simbolo": "Classe.metodo",
    "cwe": "CWE-89",
    "titulo": "título do achado"
  }
]
```

`tipo`: `nao-corrigir`, `corrigido` ou `revogada`. `execucao` é a pasta onde a marca foi lida. Localização e causa vêm do `achados.json` dessa pasta e servem para reconhecer o achado quando o `id` muda.

## 3. Coletar (Fase 0)

1. Ler `decisoes.json`, se existir.
2. Ler os relatórios por área de todas as execuções anteriores da aplicação, da mais antiga para a mais recente.
3. Gravar cada marca válida pelo `id`. Ela substitui a entrada existente se a sua execução for igual ou posterior à da entrada. Uma entrada `revogada` só é substituída por execução posterior.

Para desfazer uma decisão, o usuário troca o `tipo` da entrada para `revogada`.

## 4. Aplicar (Fase 5)

A aplicação acontece no orquestrador, depois da verificação e da comparação com a baseline. Auditores e verificador trabalham sem conhecer as decisões.

**Reconhecer o achado:** pelo `id`. Sem `id` igual, pela mesma área, mesmo arquivo e mesma causa, confirmado pela leitura do código; o achado então herda o `id` da decisão. Causa diferente no mesmo local é outro achado e segue aberto.

| Decisão | Problema no código atual | O que fazer |
|---|---|---|
| `nao-corrigir` | presente | Suprimir: fica só em `achados.json`, com o campo `decisao` |
| `nao-corrigir` | ausente | Nada a listar; manter a entrada |
| `corrigido` | ausente, confirmado pela leitura | Listar em "Corrigidos" do relatório da área, com a justificativa. Nas execuções seguintes não há mais o que listar |
| `corrigido` | presente | Reabrir: `situacao_baseline = reaberto`, campo `decisao` preenchido, caixas vazias e a frase "Marcado como corrigido em <data> (<justificativa>), mas o problema continua em `arquivo:linha`". Trocar a entrada para `revogada`, com `execucao` igual à atual |
| `corrigido` | não foi possível verificar | Manter aberto e registrar em Limitações |

**Suprimido** significa fora das listas de achados, das contagens, do top 10, das matrizes e do SARIF. O resumo mostra apenas o total. Categoria OWASP cujos achados foram todos suprimidos recebe a situação "verificada, só achados suprimidos".
