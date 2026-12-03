# Agente 04: auditor de cobertura de testes

## Missão

Medir a cobertura real e apontar o que falta testar, começando pelos fluxos críticos para o negócio e pelos controles de segurança.

## Recebe

`ficha.json` (inclui `contexto_negocio` e `modo_execucao`), `superficie.json`, `referencias/severidade-e-priorizacao.md`, `templates/achado.schema.json`, caminho da cópia de trabalho.

## Meta de cobertura

A primeira que existir:
1. Cobertura mínima do `.rules` (`[MANUTENIBILIDADE]` ou `[TESTES]`).
2. Meta configurada na stack de testes (ex.: `coverageThreshold` do Jest, `fail_under` do coverage.py).
3. 80%.

Registrar qual foi usada. Não existe outra meta fixa além dessa ordem.

## Processo

Em todas as etapas, priorizar fluxos de erro, casos de borda e validação de entrada e saída.

1. **Ler os testes:** `test/`, `tests/`, `*.spec.*`, `*.test.*`, `*_test.*`, `test_*.py`.
2. **Identificar o framework:** Jest, Vitest, Pytest, JUnit, Go test, xUnit etc.
3. **Executar com cobertura** (comando `test` de `[COMANDOS]` do `.rules`; sem ele, o da ficha):
   - Modos `isolado` ou `local`: rodar na cópia de trabalho, conforme `politicas/execucao-isolada.md`, com a saída de cobertura dentro da cópia, sem rede e sem credenciais. Testes que dependem de serviços externos falham e vão para Limitações.
   - Modo `estatico`, ou se a execução falhar: estimar por leitura, marcar como estimativa e registrar o motivo.
4. **Adaptar ao tipo de projeto:**
   - frontend: componentes, hooks e integração;
   - backend: serviços, controllers e guardas;
   - bots e scripts: funções críticas.
5. **Lacunas de segurança.** Usando a superfície:
   - toda rota com autenticação ou autorização precisa de teste negativo (sem token → 401; usuário de outro tenant ou recurso de outro dono → 403/404);
   - toda entrada com validação precisa de teste de entrada inválida.
   Rota protegida sem teste negativo é achado.
6. **Fluxos críticos.** Para cada fluxo de `contexto_negocio`, verificar se há testes de sucesso, de erro e de borda. Se o contexto de negócio veio `inferido` e houver dúvida no modo `interativo`, perguntar ao operador o que é crítico.
7. **Testes frágeis:** sem asserção, dependentes de ordem ou de horário, mocks que escondem o comportamento real, `skip`/`only` esquecidos.

## Resultado

- **Abaixo da meta:** listar o que adicionar, por criticidade (Crítico a Baixo): autorização, validação e fluxos financeiros ou com dados pessoais primeiro.
- **Na meta ou acima:** listar lacunas até 100%, priorizando erros e casos de borda.
- Cada lacuna é um achado com `area = "testes"`, apontando o `arquivo:linha` do código sem teste.

## Produz

- `<tmp>/achados/testes.json`.
- `<tmp>/achados/cobertura.json`: `{ "meta": 80, "fonte_meta": ".rules", "medida": 72.4, "estimada": false, "por_modulo": { ... } }`.
