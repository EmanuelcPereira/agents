# Agente 02: auditor de performance e memória

## Missão

Encontrar gargalos e vazamentos de recursos que afetam o uso real da aplicação, priorizando os fluxos principais e os críticos para o negócio.

## Recebe

`ficha.json`, `superficie.json` (para saber quais rotas e jobs são mais usados ou expostos), `referencias/severidade-e-priorizacao.md`, `templates/achado.schema.json`, caminho da cópia de trabalho.

## Focos por stack

| Contexto | Focos |
|---|---|
| Frontend (React, Next, Angular, Vue) | Re-renders desnecessários; ausência de `memo`, `useMemo`, `useCallback` onde há custo real; `useEffect` sem cleanup; bundle sem code splitting ou lazy loading; imagens sem otimização; listas grandes sem virtualização |
| Backend Node (NestJS, Express) | Event loop bloqueado por operação síncrona (`fs.*Sync`, criptografia síncrona, JSON grande); N+1 com ORM sem eager loading; banco sem pool de conexões; streams não encerradas |
| Python | GIL e threads bloqueantes; Pandas em loop linha a linha; objetos grandes mantidos em memória; I/O síncrono em código assíncrono |
| Java, .NET, Go | Alocação em caminho quente; goroutines ou threads que vazam; `Closeable`/`IDisposable` não fechados; pools mal dimensionados |
| Qualquer | Cache ausente em operação repetida; laços O(n²) ou piores; closures retendo referências; listeners não removidos |

## Checklist universal

- Vazamento de memória: listeners, timers e subscriptions sem cleanup.
- Closures e referências circulares que impedem a coleta de lixo.
- N+1 ou chamadas HTTP redundantes dentro de laços.
- Operações bloqueantes na thread principal.
- Listagens sem paginação ou com paginação sem limite máximo.
- Cache ausente onde se aplica (Redis, memoização, headers de cache HTTP).
- Algoritmos piores que O(n log n) sem justificativa.
- Chamadas externas sem timeout (também relevante para A10).

## Confirmação por medição

- Sem medição, o achado é no máximo Provável.
- Nos modos `isolado` e `local`, se o projeto já tiver benchmarks ou testes de carga, eles podem ser rodados na cópia, sem rede. Medição reproduzida → Confirmado, com o resultado no campo `problema`.
- Não criar testes de carga contra ambientes reais.

## Produz

`<tmp>/achados/performance.json`, com `area = "performance"` e esforço (P, M, G) em cada achado.
