# Referência: ferramentas automáticas (Fase 2)

As ferramentas cobrem todos os arquivos. Os agentes fazem a triagem: achado de ferramenta só entra no relatório depois que o código foi lido (P3).

## Regras gerais

- Rodar só as ferramentas aplicáveis à stack (`ficha.stack`) e permitidas pelo modo de execução (`politicas/execucao-isolada.md`).
- Saídas em `<tmp>/ferramentas/`, de preferência em SARIF ou JSON.
- Registrar versão, comando, escopo e situação de cada uma.
- Ferramenta indisponível → Limitações. Não instalar com `curl | sh`. Instalar só a partir de imagem oficial ou binário verificado (`politicas/execucao-isolada.md`, seção 6).
- **Dados enviados para fora:** a coluna correspondente indica o que cada ferramenta transmite. Com `sensibilidade: alta` na entrada, usar apenas ferramentas marcadas "não" ou o modo offline indicado.
- Os comandos abaixo são referência. Flags mudam entre versões: confirme na documentação da versão instalada e registre o comando efetivamente usado.

## Segredos

| Ferramenta | Comando | Executa código do projeto? | Dados enviados para fora | Modo mínimo |
|---|---|---|---|---|
| Gitleaks (árvore atual) | `gitleaks dir <copia> --redact --report-format sarif --report-path <tmp>/ferramentas/gitleaks-arvore.sarif` | não | não | estatico |
| Gitleaks (histórico Git) | `gitleaks git <projeto-original> --redact --report-format sarif --report-path <tmp>/ferramentas/gitleaks-historico.sarif` | não (só lê o Git) | não | estatico |
| TruffleHog (alternativa) | `trufflehog git file://<projeto-original> --no-verification --json` | não | não, **desde que** `--no-verification` esteja presente | estatico |

Segredo encontrado só no histórico continua comprometido. A recomendação é rotacionar a credencial, não apenas removê-la.

## SAST (análise estática de código)

| Ferramenta | Comando | Executa código do projeto? | Dados enviados para fora | Modo mínimo |
|---|---|---|---|---|
| Semgrep | `semgrep scan --config p/owasp-top-ten --config p/<linguagem> --metrics=off --sarif --output <tmp>/ferramentas/semgrep.sarif <copia>` | não | baixa regras do registro; não envia código com `--metrics=off` | estatico |
| Bandit (Python) | `bandit -r <copia> -f json -o <tmp>/ferramentas/bandit.json` | não | não | estatico |
| gosec (Go) | `gosec -fmt sarif -out <tmp>/ferramentas/gosec.sarif ./...` | não | não | estatico |
| CodeQL | conforme linguagem | sim, para linguagens compiladas (exige build) | não | isolado |

Proibido: `semgrep --config auto`, que exige envio de métricas do projeto. Para `sensibilidade: alta`, usar regras baixadas previamente (pasta local) em vez do registro.

## Dependências (SCA), SBOM e licenças

| Ferramenta | Comando | Executa código do projeto? | Dados enviados para fora | Modo mínimo |
|---|---|---|---|---|
| Trivy (vulnerabilidades e IaC) | `trivy fs --scanners vuln,misconfig --format sarif --output <tmp>/ferramentas/trivy.sarif <copia>` | não | baixa a base; a análise é local | estatico |
| Trivy (SBOM e licenças) | `trivy fs --format cyclonedx --output <tmp>/sbom.cdx.json <copia>` | não | idem | estatico |
| OSV-Scanner | `osv-scanner scan source -r --format sarif --output <tmp>/ferramentas/osv.sarif <copia>` | não | envia nome e versão dos pacotes ao osv.dev; offline: `--offline-vulnerabilities --download-offline-databases` | estatico |
| npm audit | `npm audit --package-lock-only --json` | não | envia a árvore de dependências ao registro npm | estatico |
| pnpm / yarn (Berry) | `pnpm audit --json` / `yarn npm audit --json` | não | envia a árvore de dependências ao registro | estatico |
| pip-audit | `pip-audit -r requirements.txt --no-deps --disable-pip -f json` (exige versões fixadas) | não | consulta a base de vulnerabilidades com nome e versão | estatico |
| cargo audit | `cargo audit --json` | não | baixa a base de advisories | estatico |
| govulncheck | `govulncheck -json ./...` | não | consulta vuln.go.dev por módulo | estatico |
| dotnet | `dotnet list package --vulnerable --include-transitive` | sim (o restore executa targets MSBuild) | consulta o feed NuGet | isolado |
| OWASP Dependency-Check | `dependency-check --scan <copia> --format SARIF --out <tmp>/ferramentas/` | não; resolver dependências transitivas de Maven/Gradle exige build | baixa a base NVD | estatico (sem transitivas) / isolado |

Alcançabilidade: govulncheck informa se a função vulnerável é chamada. Para outras stacks, o agente 01 verifica se o pacote ou a função vulnerável é importado e usado (ver `referencias/severidade-e-priorizacao.md`).

Licenças: verificar o SBOM contra a regra de licenças do `.rules`, se houver (ex.: em `[SEGURANÇA]` ou `[ANTIPADRÕES_PROIBIDOS]`). Sem regra, apenas listar no resumo as licenças fortes (GPL, AGPL) e as desconhecidas.

## IaC, containers e CI/CD

| Ferramenta | Comando | Executa código do projeto? | Dados enviados para fora | Modo mínimo |
|---|---|---|---|---|
| Checkov | `checkov -d <copia> -o sarif --output-file-path <tmp>/ferramentas/` (cobre Terraform, Kubernetes, Dockerfile, GitHub Actions, GitLab CI) | não | não, sem chave de API | estatico |
| Trivy config | coberto pelo scanner `misconfig` acima | não | não | estatico |
| hadolint | `hadolint -f sarif Dockerfile` | não | não | estatico |
| zizmor (GitHub Actions) | `zizmor --format sarif .github/workflows` | não | não, no modo offline | estatico |

## Qualidade e arquitetura (agentes 03 e 05)

| Ferramenta | Comando | Executa código do projeto? | Modo mínimo |
|---|---|---|---|
| lizard (complexidade, várias linguagens) | `lizard -C <ccn> -L <linhas> -w <copia>` (padrão 10 e 50, ou os limites de `[MANUTENIBILIDADE]` do `.rules`) | não | estatico |
| jscpd (duplicação) | `jscpd --threshold 3 --reporters json --output <tmp>/ferramentas/jscpd <copia>` | não | estatico |
| madge (JS/TS, ciclos) | `madge --circular --json <copia>/src` | não | estatico |
| import-linter / pydeps (Python) | conforme configuração do projeto | não | estatico |
| `go list -deps -json ./...` (Go) | | não | estatico |
| dependency-cruiser | `depcruise` com a configuração do projeto | sim, se a configuração for JS | isolado |
| Linters e type checkers do projeto | `lint` e `tipos` de `[COMANDOS]` do `.rules`; sem eles, o comando declarado no projeto | sim, quando a configuração é executável | isolado |

## Testes (agente 04)

Executor de testes do projeto com cobertura, sempre na cópia de trabalho, com a saída de cobertura dentro da cópia. Exige modo `isolado` ou `local`.
