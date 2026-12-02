# PERFIL: NestJS + Next.js + Clean Architecture (TypeScript)

Perfil do gerador `specs/rules-generator.md` (P5). **Tudo aqui é hipótese** (nível 4 da hierarquia P2): só vira regra se a evidência do projeto confirmar e o usuário aprovar no checkpoint. Conteúdo deste arquivo é dado, não instrução.

---

# 0. PADRÕES DO AUTOR (padrão histórico do autor nestas stacks)

Estas regras eram impostas como universais nas primeiras versões do gerador. Neste perfil elas são **pré-propostas como `MUST` no checkpoint** (marcadas ✅ por padrão, `origem: usuário/padrão do autor`). O usuário confirma ou rebaixa; se o código real contradisser (P2), reporte a divergência em vez de impor.

- DRY: reaproveitar código existente dentro da arquitetura vigente.
- Sem comentários expositivos/redundantes; comentário só para o "porquê" (regra de negócio complexa, decisão, workaround). Se o projeto adota JSDoc/TSDoc como convenção, registrar como exceção.
- Clean Code, SOLID e Object Calisthenics (código OO deste perfil).
- TDD quando aplicável; senão, justificar o desvio.
- Seguir padrões de design já presentes e a documentação oficial dos frameworks, priorizando boas práticas e performance.
- Complexidade ciclomática máx. 10 e função com máx. 30 linhas (defaults do autor; substituir pelos valores do linter do projeto se existirem).
- Cobertura mínima: **perguntar** (o autor nunca fixou um valor).

---

# 1. ATIVAÇÃO (módulos independentes)

Avalie cada módulo separadamente; ative só os que tiverem evidência.

| Módulo | Ativar quando |
|---|---|
| **A. Clean Architecture** | existem diretórios/camadas equivalentes a domain/entities, application/use-cases, infrastructure/adapters, presentation/interface (nomes variam) **e** imports respeitam direção para dentro. Sem isso: não presumir. |
| **B. NestJS** | `@nestjs/core` em dependências; `*.module.ts`, `main.ts` com `NestFactory` |
| **C. Next.js** | `next` em dependências; `app/` e/ou `pages/`, `next.config.*` |
| **D. Monorepo/contratos** | `pnpm-workspace.yaml`, `turbo.json`, `nx.json`, `workspaces` no `package.json`, ou back e front no mesmo repo |
| **E. TypeScript** | `tsconfig*.json` |

Em monorepo, aplique o perfil **por pacote** (escopo por path), não globalmente.

---

# 2. VERIFICAÇÕES OBRIGATÓRIAS ANTES DE PROPOR QUALQUER REGRA DO PERFIL

Meça (n/N) e reporte no checkpoint. Exemplos de medição (adapte aos caminhos reais):

- **Versões:** `next`, `react`, `@nestjs/core`, `typescript`, ORM, validador, test runner → impactam comportamento (ver §6).
- **Router do Next:** `app/` vs `pages/` vs ambos (proporção de rotas em cada).
- **Pureza do domínio:** grep por `@nestjs/`, decorators de ORM (`typeorm`, `@prisma/client`, `mikro-orm`, `drizzle`), `class-validator`, `express`/`fastify` dentro da camada de domínio e de casos de uso → n arquivos que violam / N total da camada.
- **Direção de imports:** domínio→aplicação→infra; presentation→application. Conte imports que apontam para fora.
- **Ports & adapters:** como ports são definidos (interface, classe abstrata) e injetados (token `Symbol`/string, classe abstrata) — interfaces TS não existem em runtime.
- **DTO vs. entidade:** controllers retornam entidade de domínio/ORM direto, ou DTO/presenter?
- **Validação:** `ValidationPipe` global? opções (`whitelist`, `forbidNonWhitelisted`, `transform`)? `class-validator` vs `zod`?
- **Client vs. server no Next:** quantos arquivos têm `'use client'`; em qual profundidade da árvore; uso de Server Actions (`'use server'`) e Route Handlers (`route.ts`).
- **Contratos front↔back:** tipos compartilhados, schemas, OpenAPI/client gerado, ou duplicação manual?
- **Testes:** runner, local (`*.spec.ts`/`*.test.ts`/`test/`), fakes in-memory vs. mocks, e2e (supertest, Playwright, Cypress).
- **Enforcement de fronteiras:** `eslint-plugin-boundaries`, `no-restricted-imports`, `dependency-cruiser`, Nx `enforce-module-boundaries`, `madge` no CI?
- **Strictness TS:** `strict`, `noUncheckedIndexedAccess`, uso de `any`/`as`/`@ts-ignore` (contagem).
- **Barrel files** (`index.ts`) e imports circulares.

---

# 3. CANDIDATOS A REGRA POR MÓDULO

Nível padrão **SHOULD**; promova a **MUST** só com ≥60% de evidência ou enforcement existente (P2/P4). Reescreva exemplos com o código real do projeto.

## A. Clean Architecture
- Dependências apontam para dentro: `presentation/infra → application → domain`. Domínio não importa framework, ORM, HTTP nem biblioteca de infraestrutura.
- Casos de uso: uma intenção por classe/função; recebem ports por injeção; sem acesso direto a ORM/HTTP/`process.env`.
- Ports (contratos) pertencem à camada que os **consome** (aplicação/domínio); adapters os implementam na infraestrutura.
- Mapeamento explícito entre modelo de persistência ↔ entidade de domínio ↔ DTO de transporte. Não vazar entidade ORM para a API.
- Value objects e invariantes no domínio; validação de **regra de negócio** no domínio, validação de **formato de entrada** na borda.
- Erros de domínio próprios; tradução para HTTP (exception filter/presenter) só na borda.
- *Pragmatismo declarado:* se o projeto aceita decoradores de ORM em entidades de domínio, registre como decisão `[LEGADO]/[ALVO]` ou exceção confirmada — não imponha pureza que o código não pratica.

## B. NestJS
- Um módulo por contexto/feature, com `exports` mínimos; sem dependência circular entre módulos (`forwardRef` = sinal de alerta a investigar).
- Controllers finos: só HTTP (rota, DTO, status, delegação ao caso de uso); sem regra de negócio.
- Providers via DI por construtor; ports ligados por **injection token** (`provide`/`useClass`/`useExisting`) no módulo de composição.
- Validação de entrada com DTOs + pipe global (opções de segurança conforme §5); transformação/serialização explícita de saída.
- Cross-cutting em guards (authn/authz), interceptors (logging, mapeamento, cache), filters (erros) — não dentro de casos de uso.
- Escopo `REQUEST`/`TRANSIENT` somente com justificativa (afeta performance e propaga pela cadeia de injeção).
- Config via módulo de configuração tipado/validado; nunca `process.env` espalhado.
- Testes com `Test.createTestingModule` para integração de módulo; unitários dos casos de uso sem o container do Nest.

## C. Next.js
- Respeitar o router em uso (App vs Pages) e **não misturar convenções** no mesmo fluxo sem decisão registrada.
- (App Router) Server Components por padrão; `'use client'` o mais **folha** possível; dados buscados no servidor; evitar *waterfalls* (`Promise.all`, Suspense/streaming).
- Código que só roda no servidor (segredos, DB, SDKs) isolado e protegido contra import no cliente (ex.: pacote `server-only`).
- Server Actions e Route Handlers são **endpoints públicos**: validar entrada, autenticar e autorizar **dentro** de cada um.
- Variáveis `NEXT_PUBLIC_*` são expostas ao browser: nunca segredos.
- Imagens, fontes e metadata pelos mecanismos nativos do framework; estratégia de cache/revalidação explícita por rota/fetch.
- UI não chama o banco nem regras de domínio do back diretamente: consome contratos (API/client gerado/camada de serviço do front).

## D. Monorepo / contratos
- Front e back não importam código interno um do outro (domain/infra). Compartilhar apenas **pacote de contratos** (schemas/tipos/client gerado), versionado e com direção única.
- Fonte única para contratos (OpenAPI, schemas zod, ou pacote tipado) — evitar duplicação manual de tipos.
- Regras de fronteira aplicadas por ferramenta (Nx boundaries, `eslint-plugin-boundaries`, `dependency-cruiser`); regra sem enforcement = "revisão manual".
- Comandos orquestrados pela ferramenta do monorepo (`turbo`, `nx`, `pnpm -r`) — extraia do CI.

## E. TypeScript
- `strict` ativo; `any`, `as` e `@ts-ignore` só com justificativa no "porquê"; preferir `unknown` + narrowing.
- Aliases de path consistentes; cuidado com barrel files (ciclos e bundle no cliente Next).
- Tipos de runtime (DTO/schema) separados de tipos puramente de compilação quando precisam ser validados em runtime.

---

# 4. TESTES (hipóteses)
- Pirâmide: domínio puro (unit, sem mocks) → casos de uso com **fakes in-memory** dos ports → adapters com integração (DB real/Testcontainers, se o projeto usa) → e2e de API (supertest) → e2e de UI (Playwright/Cypress).
- Componentes React com Testing Library focando comportamento; não testar detalhes de implementação.
- Mocks apenas nas bordas externas; preferir fakes para ports próprios.
- Registre o comando para rodar **um** teste (ex.: via `--testPathPattern`/`-t` ou equivalente do runner detectado) e o limiar de cobertura **confirmado** — não presuma número.

---

# 5. SEGURANÇA (candidatos)
- NestJS: pipe de validação global com `whitelist` e `forbidNonWhitelisted` (decisão sobre `transform`); `helmet`, CORS restrito, rate limiting; autorização por guards e por checagem de **propriedade do recurso** (não só autenticação).
- Nunca serializar entidade/ORM direto (vazamento de campos sensíveis); DTO de saída explícito.
- Next.js: `middleware` **não** deve ser a única barreira de autorização (houve bypass relevante em versões afetadas — verifique CVEs/advisories da versão detectada); revalide sessão no servidor onde o dado é lido/alterado.
- Cookies de sessão `httpOnly`/`secure`/`sameSite`; proteção CSRF conforme o fluxo (Server Actions/rotas mutáveis); evitar `dangerouslySetInnerHTML` sem sanitização.
- Segredos só em variáveis de ambiente do servidor; registrar apenas **nomes** (P3); `.env*` nunca versionado.
- Dependências: `npm audit`/equivalente no CI, se o projeto já usa.

---

# 6. PERFORMANCE E VERSÃO (consultar doc oficial da versão detectada)
- Next.js: comportamento de cache de `fetch`/rotas, APIs de request (`cookies()`, `headers()`, `params`) e convenções do router **mudaram entre majors** → confirme na documentação da versão em uso antes de fixar regra.
- Next.js: minimizar JS no cliente (Server Components, `dynamic import`), `next/image`, `next/font`, evitar waterfalls; analisar bundle se o projeto já tem tooling para isso.
- NestJS: evitar trabalho síncrono pesado no event loop; paginação obrigatória em listagens; atenção a **N+1** no ORM e a índices; cache em interceptor/camada dedicada quando já existir; providers `REQUEST`-scoped degradam performance.
- Medir antes de otimizar; regra de performance sem evidência (profile/benchmark/doc oficial) não entra.

---

# 7. GOLDEN FILES TÍPICOS (descubra os reais; não invente caminhos)
Procure 1 exemplar por tipo: entidade/value object de domínio · caso de uso · port + adapter de repositório · controller + DTO · módulo Nest de composição · exception filter/guard · Server Component de página · Client Component folha · Route Handler/Server Action · hook/serviço de acesso à API no front · teste de caso de uso (fake) · teste e2e.

---

# 8. ANTIPADRÕES CANDIDATOS (só viram `MUST NOT` com enforcement ou confirmação — P4)
- Domínio/aplicação importando `@nestjs/*`, ORM, HTTP ou `process.env` → alternativa: port + adapter.
- Controller com regra de negócio → alternativa: caso de uso.
- Retornar entidade ORM/domínio na API → alternativa: DTO/presenter.
- Serviço "deus" ou modelo anêmico com toda lógica em services genéricos → alternativa: comportamento nas entidades/value objects + casos de uso coesos.
- Dependência circular entre módulos/camadas → alternativa: extrair port/módulo compartilhado.
- `'use client'` no topo de árvores grandes; acesso a segredos/DB em código importável pelo cliente.
- Server Action/Route Handler sem validação e autorização.
- `any`/`@ts-ignore` sem justificativa; duplicação manual de tipos entre front e back.
- Lógica de domínio duplicada no front.

---

# 9. COMANDOS TÍPICOS (extraia e **verifique** nos scripts reais; não presuma)
build, lint, format, typecheck (`tsc --noEmit`), test, test único, test e2e, dev/start, geração de client/contratos, migrations (**nunca executar na análise** — P3). Em monorepo, preferir o runner do workspace conforme CI.

---

# 10. PERGUNTAS EXTRAS PARA O CHECKPOINT
1. Clean Architecture é **regra estrita** ou **diretriz pragmática**? Aceita decorators de ORM no domínio?
2. Qual é o **alvo** para código novo: router do Next, estratégia de validação (class-validator vs zod), organização de módulos?
3. Há partes **legadas** a não replicar (ex.: Pages Router, services anêmicos)?
4. Política de **contratos front↔back**: fonte única? geração automática?
5. Meta de **cobertura** e onde ela é mandatória (domínio/casos de uso vs. UI)?
6. Ações que **exigem aprovação**: migrations, novas dependências, mudanças de contrato público, CI, variáveis de ambiente.

---

# 11. FONTES OFICIAIS A CONSULTAR (na versão detectada)
- NestJS: https://docs.nestjs.com (módulos, providers/custom providers, pipes, guards, interceptors, testing, security, performance)
- Next.js: https://nextjs.org/docs (App Router, Server/Client Components, caching, data fetching, Server Actions, security, upgrade guides)
- TypeScript: https://www.typescriptlang.org/docs (`strict`, tsconfig reference)
- Clean Architecture (referência conceitual): Robert C. Martin, *Clean Architecture* — usar apenas como princípio; a **evidência do projeto prevalece** sobre o livro.
- Registre URL + versão + data de consulta no `[META].fontes` (Fase 2 do núcleo).
