# Referência: listas OWASP complementares

Ativadas na Fase 0 (`ficha.referencias_ativas`) conforme o tipo de projeto. Quando ativada, a lista ganha uma matriz de cobertura própria no resumo, com as mesmas quatro situações da matriz principal. O achado carrega as duas categorias, por exemplo `OWASP A01:2025` + `API1:2023`.

## OWASP API Security Top 10:2023

**Ativar quando:** há OpenAPI, GraphQL, gRPC, ou o projeto é backend ou API.
**Fonte:** https://owasp.org/API-Security/

| ID | Categoria | O que verificar |
|---|---|---|
| API1:2023 | Broken Object Level Authorization | ID de objeto em rota, query ou corpo sem checagem de dono ou tenant, em toda rota da superfície que recebe ID |
| API2:2023 | Broken Authentication | Ver A07; também chaves de API em query string e endpoints de token sem limite |
| API3:2023 | Broken Object Property Level Authorization | Respostas que devolvem campos internos (serialização da entidade inteira); mass assignment de campos protegidos |
| API4:2023 | Unrestricted Resource Consumption | Paginação sem limite máximo, upload sem limite, queries GraphQL sem limite de profundidade/complexidade, ausência de timeout e rate limit |
| API5:2023 | Broken Function Level Authorization | Rotas administrativas e métodos HTTP sensíveis sem checagem de papel (matriz de autorização) |
| API6:2023 | Unrestricted Access to Sensitive Business Flows | Fluxos críticos do contexto de negócio sem anti-automação (compra, cadastro, emissão) |
| API7:2023 | Server Side Request Forgery | Ver A01 (SSRF) |
| API8:2023 | Security Misconfiguration | Ver A02; também CORS, verbos HTTP desnecessários, introspecção GraphQL em produção |
| API9:2023 | Improper Inventory Management | Versões antigas de API ainda roteadas, rotas sem documentação, ambientes de teste expostos |
| API10:2023 | Unsafe Consumption of APIs | Dados de APIs de terceiros usados sem validação; redirecionamentos seguidos às cegas; ausência de TLS ou timeout nas chamadas |

## OWASP Mobile Top 10:2024

**Ativar quando:** `AndroidManifest.xml`, `Info.plist`, `pubspec.yaml`, React Native ou equivalente.
**Fonte:** https://owasp.org/www-project-mobile-top-10/

| ID | Categoria | O que verificar |
|---|---|---|
| M1 | Improper Credential Usage | Chaves e credenciais no binário ou em recursos |
| M2 | Inadequate Supply Chain Security | SDKs de terceiros, dependências nativas |
| M3 | Insecure Authentication/Authorization | Autorização decidida no app; biometria sem vínculo com o backend |
| M4 | Insufficient Input/Output Validation | Deep links, WebViews com JavaScript e bridges, intents exportados |
| M5 | Insecure Communication | Cleartext permitido, ausência de pinning onde exigido, validação de certificado desligada |
| M6 | Inadequate Privacy Controls | Dados pessoais em logs, backups, área de transferência |
| M7 | Insufficient Binary Protections | Ofuscação e detecção de adulteração, conforme o risco |
| M8 | Security Misconfiguration | `android:debuggable`, `allowBackup`, componentes exportados |
| M9 | Insecure Data Storage | Tokens em SharedPreferences/UserDefaults sem Keystore/Keychain; banco local sem criptografia |
| M10 | Insufficient Cryptography | Ver A04 |

## OWASP Top 10 for LLM Applications 2025

**Ativar quando:** o projeto chama modelos de linguagem ou usa frameworks de LLM.
**Fonte:** https://genai.owasp.org/

| ID | Categoria | O que verificar |
|---|---|---|
| LLM01:2025 | Prompt Injection | Entrada do usuário ou conteúdo externo (documentos, páginas, e-mails) concatenado no prompt sem separação; ausência de defesa contra injeção indireta |
| LLM02:2025 | Sensitive Information Disclosure | Dados pessoais ou segredos enviados ao modelo; respostas sem filtro; logs de prompts com dados sensíveis |
| LLM03:2025 | Supply Chain | Modelos, adaptadores ou datasets de origem não verificada; `trust_remote_code=True` |
| LLM04:2025 | Data and Model Poisoning | Fontes de fine-tuning ou de RAG alimentadas por usuários sem curadoria |
| LLM05:2025 | Improper Output Handling | Saída do modelo usada em SQL, shell, HTML, `eval` ou chamadas de API sem validação |
| LLM06:2025 | Excessive Agency | Ferramentas do agente com permissões amplas; ações destrutivas sem confirmação humana |
| LLM07:2025 | System Prompt Leakage | Segredos ou regras de autorização dentro do system prompt |
| LLM08:2025 | Vector and Embedding Weaknesses | Base vetorial sem separação por tenant ou sem controle de acesso por documento |
| LLM09:2025 | Misinformation | Respostas usadas em decisões sem verificação ou citação de fonte |
| LLM10:2025 | Unbounded Consumption | Sem limite de tokens, requisições ou custo por usuário |
