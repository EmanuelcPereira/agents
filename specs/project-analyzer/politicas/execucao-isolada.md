# Política: execução isolada

Rodar testes, build, lint ou instalação de dependências executa código controlado pelo projeto auditado: scripts `postinstall`, `setup.py`, plugins de build, arquivos de configuração em JavaScript, o próprio código dos testes. Um repositório comprometido (o cenário que a categoria A03 procura) executaria código na máquina do auditor. Esta política define onde e como isso pode acontecer.

## 1. Diretório temporário privado

- Criar com a API da linguagem ou do sistema que gera nome aleatório e permissão restrita: `mktemp -d`, `tempfile.mkdtemp()`, `fs.mkdtemp()`, `os.MkdirTemp()`. No POSIX, confirmar permissão `700`.
- Estrutura: `<tmp>/copia/`, `<tmp>/ferramentas/`, `<tmp>/achados/`, `ficha.json`, `superficie.json`, `achados-brutos.json`, `git-estado-inicial.txt`.
- Apagado na Fase 6, também em caso de falha ou interrupção (use `trap` ou `try/finally`).

## 2. Cópia de trabalho

Todo comando que pode gravar arquivos roda em `<tmp>/copia/`, nunca no projeto original.

- Copiar a árvore atual do projeto (inclusive alterações não commitadas), excluindo `ficha.pastas_excluidas` e o diretório `.git`.
- Não copiar arquivos de segredo: `.env*` (exceto `.env.example`, `.env.sample`), `*.pem`, `*.key`, `*.p12`, `*.pfx`, `*.jks`, `id_rsa*`, `credentials*`, `*.kdbx`. A ausência deles pode fazer testes falharem; isso vai para Limitações.
- A varredura do histórico Git (gitleaks) roda no projeto original, que ela só lê.
- Na Fase 6, a verificação de integridade (`git status --porcelain`) é feita no original.

## 3. Modos de execução

| Modo | O que pode rodar | Quando usar |
|---|---|---|
| `estatico` | Só ferramentas que leem arquivos sem executar código do projeto (marcadas "não" na coluna "Executa código do projeto?" de `referencias/ferramentas.md`) | Sem Docker/Podman; projeto de origem desconhecida; entrada `sensibilidade: alta` sem runtime de container |
| `isolado` | Tudo, dentro de container com as restrições da seção 4 | Padrão quando Docker ou Podman está disponível |
| `local` | Tudo, direto na máquina, sobre a cópia de trabalho | Só com confirmação explícita do operador nesta execução; nunca no modo `autonomo` |

No modo `estatico`:
- O agente 04 estima a cobertura por leitura e marca o resultado como estimativa.
- O agente 02 não confirma achados por medição.
- Linters que carregam configuração executável (ex.: `eslint.config.js`) não rodam.

Tudo isso vai para Limitações.

## 4. Container (modo `isolado`)

Restrições obrigatórias:

```text
--network none                      # na etapa de execução (testes, build, lint)
--read-only                         # sistema de arquivos raiz somente leitura
--tmpfs /tmp:rw,noexec,nosuid,size=1g
--cap-drop ALL
--security-opt no-new-privileges
--user <uid>:<gid>                  # usuário sem privilégios, nunca root
--memory 4g --cpus 2 --pids-limit 512
-v <tmp>/copia:/work:rw             # única montagem de escrita
```

Proibido montar:
- o socket do Docker;
- o HOME do usuário;
- `~/.ssh`, `~/.aws`, `~/.npmrc`, `~/.pypirc` ou qualquer arquivo de credencial;
- o agente SSH;
- variáveis de ambiente do host. O container começa com ambiente limpo.

Imagem: imagem oficial do runtime do projeto (versão de `ficha.stack.runtime_versoes`), fixada por digest. Registrar a imagem e o digest no resumo.

### Duas etapas

1. **Instalação de dependências** (rede habilitada, sem segredos, sem montagens do host):
   - Preferir o comando que respeita o lockfile e desativa scripts: `npm ci --ignore-scripts`, `pnpm install --frozen-lockfile --ignore-scripts`, `yarn install --immutable --mode=skip-build` (Yarn Berry), `pip install --require-hashes --only-binary=:all:` quando o projeto permitir.
   - Gerenciadores que executam código na instalação (plugins do Maven e Gradle, `setup.py`, `dotnet restore` com targets do projeto) já são execução. O container contém o efeito, mas o código-fonte pode sair pela rede nessa etapa. Para projetos com `sensibilidade: alta`, usar um espelho interno de pacotes (Nexus, Artifactory) numa rede restrita, ou não instalar e registrar em Limitações.
   - Se `--ignore-scripts` quebrar a instalação, não reativar scripts sem confirmação do operador.
2. **Execução** (testes, cobertura, build, lint) com `--network none`. Testes que precisam de banco, fila ou serviço externo falham e são registrados em Limitações. Não fornecer credenciais para fazê-los passar.

Limites de tempo: 15 minutos por etapa. Ao estourar, interromper e registrar em Limitações.

## 5. Modo `local`

Mesmo com confirmação do operador:
- Rodar na cópia de trabalho, nunca no original.
- Rodar com ambiente limpo (`env -i` com `PATH` e `HOME` mínimos), sem credenciais de produção, sem conexão com serviços reais.
- Instalar dependências com scripts desativados, como no modo isolado.
- Registrar no resumo que a auditoria rodou em modo `local` e quem confirmou.

## 6. Ferramentas da própria auditoria

As ferramentas da auditoria também são uma cadeia de suprimentos:
- Usar versões fixadas, de imagens oficiais por digest ou binários com checksum ou assinatura verificados.
- Registrar a versão de cada uma no resumo.
- Preferir rodá-las também em container, com a cópia montada somente leitura.
