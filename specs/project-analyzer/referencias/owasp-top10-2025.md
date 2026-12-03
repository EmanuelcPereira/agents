# Referência: OWASP Top 10:2025

Fonte oficial: https://top10.owasp.org/ (redireciona para a edição vigente, https://top10.owasp.org/2025/).

- Antes da Fase 3, o agente 01 lê as páginas das categorias aplicáveis à stack (não todas, se a stack não as exercita), para obter "como prevenir", os CWEs mapeados e cenários de ataque atuais.
- Se a edição vigente no site divergir desta tabela (nova edição, categoria renomeada), vale o site: registrar a divergência no relatório e atualizar a matriz.
- Se o site estiver inacessível, usar esta tabela e registrar em Limitações.

## Categorias

| ID | Categoria | URL |
|---|---|---|
| A01:2025 | Broken Access Control (inclui SSRF) | https://top10.owasp.org/2025/A01_2025-Broken_Access_Control/ |
| A02:2025 | Security Misconfiguration | https://top10.owasp.org/2025/A02_2025-Security_Misconfiguration/ |
| A03:2025 | Software Supply Chain Failures | https://top10.owasp.org/2025/A03_2025-Software_Supply_Chain_Failures/ |
| A04:2025 | Cryptographic Failures | https://top10.owasp.org/2025/A04_2025-Cryptographic_Failures/ |
| A05:2025 | Injection | https://top10.owasp.org/2025/A05_2025-Injection/ |
| A06:2025 | Insecure Design | https://top10.owasp.org/2025/A06_2025-Insecure_Design/ |
| A07:2025 | Authentication Failures | https://top10.owasp.org/2025/A07_2025-Authentication_Failures/ |
| A08:2025 | Software or Data Integrity Failures | https://top10.owasp.org/2025/A08_2025-Software_or_Data_Integrity_Failures/ |
| A09:2025 | Security Logging and Alerting Failures | https://top10.owasp.org/2025/A09_2025-Security_Logging_and_Alerting_Failures/ |
| A10:2025 | Mishandling of Exceptional Conditions | https://top10.owasp.org/2025/A10_2025-Mishandling_of_Exceptional_Conditions/ |

## Regras de uso

1. Todo achado de segurança traz `OWASP A0X:2025` e, quando aplicável, o CWE.
2. Se nenhuma categoria encaixar com precisão, usar a mais próxima e justificar em uma linha.
3. A matriz de cobertura lista as 10 categorias com uma situação:
   - **Com achados**
   - **Verificada sem achados:** dizer o que foi verificado (ferramentas e arquivos)
   - **Não aplicável:** com justificativa
   - **Não verificada:** com motivo

## Checklist por categoria

Itens marcados com 🔧 costumam ser cobertos por ferramenta (Fase 2). Os demais dependem de leitura e rastreio de fluxo.

### A01: Broken Access Control
- IDOR/BOLA: identificador de recurso vindo do usuário sem checagem de dono ou tenant.
- Autorização validada só no frontend.
- Rotas ou handlers sem guarda, usando a matriz de autorização da superfície. Comparar rotas irmãs (ex.: GET protegido e DELETE não).
- Escalação de privilégio horizontal ou vertical; funções administrativas acessíveis por papel comum.
- Confiança em claims do token ou campos do corpo para decidir papel (ex.: `isAdmin` vindo do cliente).
- CORS aberto com credenciais (`Access-Control-Allow-Origin` refletido + `Allow-Credentials: true`).
- SSRF: URL controlada pelo usuário sem allowlist; acesso a metadados de nuvem (169.254.169.254).
- Path traversal em download, upload ou leitura de arquivo. 🔧
- Mass assignment: corpo da requisição ligado direto à entidade.
- Open redirect (CWE-601).

### A02: Security Misconfiguration
- Debug ligado em produção (`DEBUG=True`, `NODE_ENV` ausente, stack traces expostos).
- Credenciais ou portas padrão.
- Headers ausentes: CSP, `X-Frame-Options` ou `frame-ancestors`, `X-Content-Type-Options`, `Referrer-Policy`, HSTS.
- Directory listing; endpoints de diagnóstico expostos (actuator, `/metrics`, `/debug`, Swagger em produção).
- XXE: parser XML com entidades externas habilitadas. 🔧
- IaC e container: usuário root, `privileged`, bucket público, security group aberto, imagem `latest`. 🔧
- `.env` ou arquivo de configuração com segredo versionado (verificar com `git ls-files`). 🔧

### A03: Software Supply Chain Failures
- Dependências com CVE ativo Crítico ou Alto, com alcançabilidade avaliada. 🔧
- Lockfile ausente, ignorado ou fora de sincronia com o manifesto.
- Versões não fixadas (`^`, `~`, `*`, `latest`) em dependências críticas.
- Typosquatting ou pacotes suspeitos (nome próximo de um popular, poucos downloads, publicação recente).
- **Dependency confusion:** pacote interno cujo nome também pode ser resolvido no registro público; `.npmrc`/`pip.conf` sem escopo ou sem `index-url` exclusivo para pacotes internos.
- Scripts `postinstall`/`preinstall` incomuns em dependências.
- CI com actions, includes ou imagens não fixadas por SHA ou digest. 🔧
- Imagem base desatualizada. 🔧
- Ausência de SBOM ou de verificação de integridade (o SBOM gerado na Fase 2 entra no relatório).

### A04: Cryptographic Failures
- MD5, SHA1, ECB, DES, RC4, RSA < 2048 bits. 🔧
- Chave ou IV fixos no código; segredo em código. 🔧
- `Math.random`, `random` ou equivalente usado para token, senha ou identificador de segurança.
- Senha com hash rápido (sem bcrypt, scrypt ou argon2), sem salt ou com custo baixo.
- TLS desabilitado ou validação de certificado desligada (`rejectUnauthorized: false`, `verify=False`). 🔧
- Dados sensíveis sem criptografia em trânsito ou em repouso.

### A05: Injection
- SQL, NoSQL, LDAP, comando de SO, template (SSTI), XPath, expression language. 🔧
- Concatenação de string em query; ORM com query bruta.
- XSS: `dangerouslySetInnerHTML`, `innerHTML`, `v-html`, `bypassSecurityTrust*`, filtros `safe`/`|raw` sem sanitização. 🔧
- `eval`, `exec`, `Function()`, `child_process`, `subprocess` com `shell=True` e entrada externa. 🔧
- Header e CRLF injection.
- Prototype pollution (CWE-1321) em merge profundo de objetos vindos do cliente.

### A06: Insecure Design
- Fluxos sem limite de abuso: rate limiting, anti-automação, limite de tamanho e quantidade.
- Regra de negócio validada só no cliente.
- Ausência de separação entre tenants.
- Recuperação de conta frágil (perguntas secretas, token previsível ou sem expiração).
- Condições de corrida em fluxos de valor (saldo, estoque, aprovação) sem lock ou idempotência.
- Fluxos críticos do contexto de negócio sem modelo de ameaças evidente (pagamento, autenticação, upload, emissão de documento).

### A07: Authentication Failures
- Token sensível em `localStorage` ou `sessionStorage`.
- Cookie de sessão sem `HttpOnly`, `Secure` e `SameSite`.
- CSRF: sem token anti-CSRF e sem `SameSite` adequado.
- JWT sem expiração, aceitando `alg: none`, segredo HMAC fraco ou fixo, sem validação de `aud`/`iss`.
- OAuth/OIDC: sem `state`, `nonce` ou PKCE; `redirect_uri` sem validação exata.
- Login sem rate limiting ou bloqueio progressivo; mensagens que permitem enumerar usuários.
- Política de senha fraca.
- Sessão não invalidada no logout ou na troca de senha; sessão sem rotação após login.
- Ausência de MFA em operações críticas.

### A08: Software or Data Integrity Failures
- Desserialização insegura: `pickle`, `yaml.load` sem `SafeLoader`, `ObjectInputStream`, `BinaryFormatter`, `unserialize`. 🔧
- Atualizações ou artefatos sem assinatura ou verificação de integridade.
- Pipeline de CI/CD modificável sem revisão; segredos de CI acessíveis em pipelines de merge request de forks.
- Scripts de CDN de terceiros sem SRI.
- Upload sem validação de tipo (por conteúdo, não só extensão), tamanho e destino.

### A09: Security Logging and Alerting Failures
- Dados sensíveis em log: tokens, senhas, CPF e outros dados pessoais (LGPD), payload completo.
- Ausência de log em falha de login, acesso negado e ação administrativa.
- Logs sem integridade ou sem correlação (ID de requisição).
- Ausência de alerta para eventos de segurança.
- Log injection (entrada do usuário com quebra de linha gravada sem tratamento).

### A10: Mishandling of Exceptional Conditions
- `catch` vazio ou genérico que engole o erro.
- **Fail-open:** erro em autorização ou validação que libera o acesso.
- Recursos não liberados em erro (conexões, arquivos, locks).
- Ausência de tratamento de exceção em fluxos críticos; promises rejeitadas sem tratamento.
- Mensagens de erro que expõem estrutura interna (SQL, caminhos, stack).
- Condições de corrida e estado inconsistente após falha parcial (sem transação ou rollback).
- Chamadas externas sem timeout.

## Focos por stack

| Contexto | Focos adicionais |
|---|---|
| Frontend (React, Next, Angular, Vue) | Segredos em `REACT_APP_*`, `NEXT_PUBLIC_*`, `VITE_*`; ausência de CSP; `target="_blank"` sem `rel="noopener"`; `postMessage` sem checagem de origem; Server Actions e rotas de API do Next sem autorização |
| Backend Node (NestJS, Express) | DTO sem validação ou permissiva (`whitelist`/`forbidNonWhitelisted`); ausência de rate limiting; `helmet` ausente; prototype pollution; ReDoS (CWE-1333) |
| Python (Django, FastAPI, Flask, bots) | `pickle`, `yaml.load`, SSRF via `requests`, SSTI com Jinja, `DEBUG=True`, `.env` versionado, `subprocess` com `shell=True` |
| Java, .NET, Go, Rust | Desserialização, XXE, blocos `unsafe`, reflexão com entrada externa, TLS customizado, SpEL/OGNL |
| Automação e robôs (Selenium, Playwright, RPA) | Credenciais em scripts ou variáveis do robô; navegador com `--no-sandbox` ou `--disable-web-security`; capturas de tela e logs com dados pessoais; cookies de sessão persistidos em disco |
| IaC, Docker, Kubernetes | Segredos na imagem ou em `ENV`; tag `latest`; root; `privileged`; `hostPath`; portas e buckets públicos; RBAC amplo |

## Falhas não catalogadas

Lógica de negócio e encadeamento de falhas menores: reportar como Provável ou Suspeito, com o raciocínio do ataque passo a passo. Nunca declarar "zero-day".
